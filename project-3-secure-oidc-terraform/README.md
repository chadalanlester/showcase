# Project 3: Secure GitHub OIDC Terraform Pipeline (AWS)

**Goal:** run Terraform from GitHub Actions through AWS **OIDC**, with no long-lived keys, to deploy a hardened S3 bucket: KMS-encrypted, versioned, public access blocked, with access logs going to a separate log bucket.

## What the Terraform builds

[`terraform/main.tf`](terraform/main.tf) creates:

- a primary bucket and a `-logs` bucket, both versioned, both with all four public-access blocks on
- a customer-managed KMS key (rotation enabled, 10-day deletion window) used for SSE on both buckets
- access logging from the primary bucket to `-logs` under `access/`
- `BucketOwnerPreferred` ownership controls on the log bucket

## Pipeline

GitHub runs the copies in the repo root's `.github/workflows/`. The `.github/` folder inside this project holds older copies.

- [`tf-plan-proj3.yml`](../.github/workflows/tf-plan-proj3.yml) runs on pull requests and on pushes to `main` that touch this folder. It runs a tfsec scan, then authenticates through OIDC (`aws-actions/configure-aws-credentials` with `role-to-assume`) and runs `terraform plan`. **tfsec is report-only for now:** the step always exits 0, so a finding can't fail the job.
- [`tf-apply-proj3.yml`](../.github/workflows/tf-apply-proj3.yml) runs `terraform apply -auto-approve` on push to `main`.

**The apply workflow is currently disabled.** It has no remote state backend, so every run starts from empty state and cannot see what an earlier run created. Re-enabling it needs an S3 backend with locking and a manual approval gate in place of `-auto-approve`.

## Evidence

[docs/evidence-20250901-134312.md](docs/evidence-20250901-134312.md) shows, for both buckets, read back after the apply: `aws:kms` encryption with the CMK, versioning `Enabled`, all four public-access blocks `true`, and access logging to `-logs`. Account IDs and key IDs are redacted.

## Setup

### A) Create the AWS IAM role for OIDC

1. In AWS IAM → Roles → **Create role** → **Web identity**:
   - Identity provider: *GitHub* (add the `token.actions.githubusercontent.com` OIDC provider if it's missing)
   - Audience: `sts.amazonaws.com`
2. Trust policy (replace `OWNER` and `REPO`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
      "StringLike": { "token.actions.githubusercontent.com:sub": "repo:OWNER/REPO:*" }
    }
  }]
}
```

3. Permissions policy. **The lab role was broad:** `s3:*` on `*` lets the pipeline change every bucket in the account. That isn't least privilege, and creating the KMS key needs KMS permissions on top of it. A scoped version limits S3 to the two buckets and KMS to key management. The sketch below has **not yet been tested** against this Terraform:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TheTwoBucketsOnly",
      "Effect": "Allow",
      "Action": [
        "s3:CreateBucket", "s3:DeleteBucket", "s3:ListBucket",
        "s3:GetBucket*", "s3:PutBucket*",
        "s3:GetEncryptionConfiguration", "s3:PutEncryptionConfiguration",
        "s3:GetLifecycleConfiguration", "s3:GetReplicationConfiguration",
        "s3:GetAccelerateConfiguration"
      ],
      "Resource": ["arn:aws:s3:::BUCKET_NAME", "arn:aws:s3:::BUCKET_NAME-logs"]
    },
    {
      "Sid": "CreateTheKey",
      "Effect": "Allow",
      "Action": ["kms:CreateKey", "kms:TagResource"],
      "Resource": "*",
      "Condition": { "StringEquals": { "aws:RequestTag/Project": "sre-showcase" } }
    },
    {
      "Sid": "ManageTaggedKeys",
      "Effect": "Allow",
      "Action": [
        "kms:DescribeKey", "kms:GetKeyPolicy", "kms:GetKeyRotationStatus",
        "kms:EnableKeyRotation", "kms:ListResourceTags", "kms:ScheduleKeyDeletion"
      ],
      "Resource": "*",
      "Condition": { "StringEquals": { "aws:ResourceTag/Project": "sre-showcase" } }
    }
  ]
}
```

4. Save the role ARN to the repo secret `PROJ3_OIDC_ROLE_ARN`, and the bucket name to `PROJ3_BUCKET_NAME`.
