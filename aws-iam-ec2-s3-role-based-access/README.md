# AWS IAM, EC2 and S3: Role-Based Access

A hands-on AWS learning project documenting IAM user and group management, EC2 instance deployment, S3 permissions, and role-based access from EC2 to S3.

> **Learning project:** This repository records a guided practice session. It is not a production deployment or a production-ready security reference architecture.

## Architecture

![AWS architecture: EC2 to S3 using an IAM role](assets/ec2-to-s3-iam-role-architecture.svg)

### How the access flow works

1. The EC2 instance `user_server_Merlin` has the IAM role `Custom_EC2_to_S3` attached.
2. The role trusts the EC2 service and has the `AmazonS3FullAccess` managed policy attached for this lab.
3. The EC2 instance obtains temporary credentials through its instance profile and the instance metadata service.
4. AWS CLI uses those credentials to send an S3 request.
5. S3 evaluates the request against the role's permissions and returns the bucket list when authorized.

## Lab resources

| Resource | Lab value |
|---|---|
| First IAM user | `user1` |
| IAM group | `Server_team` |
| EC2 instance | `user_server_Merlin` |
| AMI | Amazon Linux 2023 (64-bit) |
| Instance type | `t3.micro` |
| Second IAM user | `user2` |
| Custom S3 policy | `custom_policy_merlin` |
| IAM role | `Custom_EC2_to_S3` |
| Role trusted service | EC2 |
| Role permission policy | `AmazonS3FullAccess` |

## Practical documentation

The [PRACTICAL_STEPS.md](PRACTICAL_STEPS.md) file records the console steps in sequence:

- Root-user sign-in and creation of `user1`
- EC2 permission check and policy assignment
- EC2 instance launch and verification
- Existing S3 bucket inspection
- IAM group creation and adding `user1`
- Customer-managed S3 policy and second-user setup
- IAM role creation, attachment to EC2, and before/after CLI verification

## Verification

Run this command in the EC2 terminal:

```bash
aws s3 ls
```

- **Before role attachment:** the practical returned an unable-to-locate-credentials error.
- **After role attachment:** the command returned the available S3 bucket list.

This demonstrates how an EC2 instance can use temporary credentials from an attached IAM role instead of storing long-term AWS access keys on the instance.

## Repository contents

- [Architecture diagram](assets/ec2-to-s3-iam-role-architecture.svg) — vector diagram showing the IAM account setup and the EC2-to-S3 request flow.
- [Practical steps](PRACTICAL_STEPS.md) — step-by-step console workflow and verification record.

## Accuracy and security notes

- The S3 bucket check in this exercise inspected existing buckets; this workflow does not document creating a new bucket.
- The VPC and subnet were selected in the EC2 launch workflow; this practical record does not claim that a new VPC was created.
- The exact S3 actions/resource ARNs in the custom policy should be checked in the AWS account; they are not guessed here.
- The PDF practical record and LinkedIn infographic can be attached separately to the LinkedIn post. The source PDF identifies the custom policy as `custom_policy_merlin`; verify the actual policy name in AWS if your console shows a different label.
- `AmazonS3FullAccess` is broad. For real workloads, use least-privilege permissions scoped to the required bucket and actions.
- Never commit AWS passwords, access keys, secret keys, `.pem` private keys, account identifiers, or other credentials.
