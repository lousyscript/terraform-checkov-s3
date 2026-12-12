![checkov](https://github.com/lousyscript/terraform-checkov-s3/actions/workflows/checkov.yml/badge.svg)

# Catching S3 Misconfigurations Before Deployment: Terraform + Checkov

I rebuilt my public S3 bucket lab as Terraform code and scanned it with **Checkov** before deploying anything. The scanner caught the same mistakes I had made by hand in an earlier lab and later found in CloudTrail, this time before they could exist in AWS.

**Tools:** Terraform, Checkov, AWS CLI, IAM
**Region:** eu-north-1 (Stockholm)

## Result

| | Passed | Failed | Skipped |
|---|---|---|---|
| Insecure code | 6 | 12 | 0 |
| Secure code | 13 | 0 | 4 |

![checkov before summary](screenshots/02-checkov-before-summary.png)

![checkov after](screenshots/05-checkov-after.png)

## 1. Setup
- Installed Terraform, the AWS CLI, and Checkov
- Created a dedicated IAM user (`terraform-lab`) with **no console access**, used through a named CLI profile
- Added a `.gitignore` before anything else, since Terraform state can contain secrets

![terraform init validate](screenshots/01-terraform-init-validate.png)

## 2. The insecure code (scanned, never deployed)

```hcl
resource "aws_s3_bucket_public_access_block" "site" {
  bucket                  = aws_s3_bucket.site.id
  block_public_acls       = false
  block_public_policy     = false
  ignore_public_acls      = false
  restrict_public_buckets = false
}

resource "aws_s3_bucket_policy" "public_read" {
  bucket = aws_s3_bucket.site.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid       = "PublicRead"
      Effect    = "Allow"
      Principal = "*"
      Action    = "s3:GetObject"
      Resource  = "${aws_s3_bucket.site.arn}/*"
    }]
  })
}
```

I ran `checkov -d .` and never ran `terraform apply` on this version.

## 3. What Checkov found

| Check | Finding | What I did |
|---|---|---|
| `CKV_AWS_53`, `54`, `55`, `56` | The four Block Public Access settings are off | Fixed |
| `CKV_AWS_70` | Policy allows an action to `Principal: "*"` | Fixed (removed the policy) |
| `CKV2_AWS_6` | Bucket has no effective public access block | Fixed |
| `CKV_AWS_21` | Versioning is off | Fixed |
| `CKV2_AWS_61` | No lifecycle configuration | Fixed |
| `CKV_AWS_145` | Not encrypted with KMS | Skipped |
| `CKV_AWS_144` | No cross-region replication | Skipped |
| `CKV_AWS_18` | No access logging | Skipped |
| `CKV2_AWS_62` | No event notifications | Skipped |

![checkov before public access](screenshots/03-checkov-before-public-access.png)

![checkov before hygiene](screenshots/04-checkov-before-hygiene.png)

**Passing doesn't mean safe.** `CKV_AWS_93` (policy doesn't lock everyone out) *passed* for my public policy, because it checks one narrow rule. The same policy failed `CKV_AWS_70`. A scan is only as good as the rules it runs.

## 4. The secure code

```hcl
resource "aws_s3_bucket" "site" {
  bucket = "lousy-tf-lab-33"

  #checkov:skip=CKV_AWS_145:Default SSE-S3 encryption is enough for a lab; a KMS key adds monthly cost
  #checkov:skip=CKV_AWS_144:Cross-region replication needs a second bucket and adds cost
  #checkov:skip=CKV_AWS_18:Access logging needs a separate log bucket; accepted risk for a lab
  #checkov:skip=CKV2_AWS_62:No consumers for event notifications in this lab
}

resource "aws_s3_bucket_public_access_block" "site" {
  bucket                  = aws_s3_bucket.site.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "site" {
  bucket = aws_s3_bucket.site.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "site" {
  bucket     = aws_s3_bucket.site.id
  depends_on = [aws_s3_bucket_versioning.site]

  rule {
    id     = "cleanup"
    status = "Enabled"
    filter {}

    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }

    noncurrent_version_expiration {
      noncurrent_days = 30
    }
  }
}
```

The full file is `main.tf` in this repo.

**Accepted risks:** four checks are skipped, so "0 failed" doesn't mean "nothing to improve". I wrote the reason next to each skip, instead of ignoring the findings. In production I'd turn on KMS encryption and access logging.

## 5. Deploy, verify, destroy

```powershell
terraform plan     # Plan: 4 to add, 0 to change, 0 to destroy
terraform apply
terraform destroy  # 4 destroyed
```

In the S3 console I confirmed all four Block Public Access settings were on, versioning was enabled, and the lifecycle rule `cleanup` was active. Then I destroyed everything so nothing keeps running.

Screenshots:
- ![terraform apply](screenshots/06-terraform-apply.png)
- ![console block public access](screenshots/07-console-block-public-access.png)
- ![console versioning](screenshots/08-console-versioning.png)
- ![console lifecycle](screenshots/09-console-lifecycle.png)
- ![terraform destroy](screenshots/10-terraform-destroy.png)

## 6. A real error I hit
The first `terraform apply` failed with `AccessDenied` on `s3:CreateBucket`: the lab user had no identity-based policy allowing S3 actions. I attached the S3 policy to the user and the second apply worked. The error names the exact action that was missing, which makes least-privilege problems easy to diagnose.

## 7. CI: Checkov on every push and pull request

A GitHub Actions workflow runs Checkov on the Terraform in this repo. It has no AWS credentials, because it only reads the code.

**Test:** I opened a pull request that added a bucket with all four Block Public Access settings off. The check failed with **11 failed checks**, and I closed the PR without merging.

![Pipeline passing on main](screenshots/11-actions-pass.png)

![Checkov log with 11 failed checks](screenshots/12-actions-fail-log.png)

![Pull request blocked by the failing check](screenshots/13-pr-checkov-fail.png)

**What went wrong first:** my first test PR passed, because I had put `insecure.tf` inside `.github/workflows` instead of the repo root, so Checkov never scanned it. Testing the pipeline with a known-bad file is what exposed it. A green check only means the rules that ran passed.

**Trade-offs:** the workflow pins Checkov to the version I tested (3.4.14) for reproducible results. The cost is that I have to bump it on purpose to get newer rules.

## 8. What I learned
- A scanner can catch misconfigurations **before** deployment. The same mistakes took me a day to find by hand in CloudTrail.
- Suppressing a check with a written reason is better than ignoring it.
- Terraform state can hold secrets. Never commit `terraform.tfstate`, `.terraform/`, or access keys.
- Checkov reads **code**. It can't see what is actually running in an account, which is where a runtime scanner (my mini-CSPM) comes in.
- Rule IDs and the number of checks vary between Checkov versions, so I record the version I used (3.4.14).

## 9. Next steps
- Add the VPC and IAM role labs as Terraform
- Make the Checkov check mandatory for merges into `main`
- Build the mini-CSPM in Python (boto3) to check the live account
