# AWS IAM, EC2 and S3: Role-Based Access

A hands-on AWS learning exercise documenting IAM user and group management, EC2 deployment, S3 permissions, and role-based access from EC2 to S3.

> Learning project: this repository records a practice session. It is not a production deployment or security reference architecture.

## Architecture

![EC2 to S3 access using an IAM role](assets/ec2-to-s3-iam-role-architecture.png)

### Request flow

1. The EC2 instance `user_server_Merlin` is configured with the IAM role `Custom_EC2_to_S3`.
2. The role trusts the EC2 service and has the `AmazonS3FullAccess` managed policy attached, as used in the lab.
3. The EC2 instance obtains temporary credentials through its instance profile/metadata service.
4. AWS CLI sends the S3 request using those credentials.
5. S3 authorizes the request and returns the bucket listing when the request is permitted.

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

## Practical sequence

1. Sign in to the AWS Management Console as the root user.
2. Create IAM user `user1` with console access and configure the password settings used in the exercise.
3. Sign in as `user1` in a separate/incognito browser session and test EC2 access.
4. From the root account, attach `AmazonEC2FullAccess` directly to `user1` and verify access.
5. As `user1`, launch `user_server_Merlin` with Amazon Linux 2023 (64-bit), instance type `t3.micro`, a key pair, selected VPC/subnet, SSH security-group rule, and root EBS storage.
6. Return to the root account and inspect the existing S3 general-purpose buckets.
7. Create IAM group `Server_team` and add `user1`.
8. Create the customer-managed S3 policy `custom_policy_merlin` with the IAM visual editor. The exact S3 actions and resource ARNs should match the choices made in the training console; they are not inferred here.
9. Create IAM user `user2` and configure its console access and S3-related permissions as performed in the session.
10. Create IAM role `Custom_EC2_to_S3`, select EC2 as the trusted entity/use case, and attach `AmazonS3FullAccess`.
11. Connect to the EC2 instance using EC2 Instance Connect and run the S3 list command before attaching the role.
12. Attach `Custom_EC2_to_S3` to the instance through **Actions → Security → Modify IAM role**.
13. Reconnect and run the same command to verify S3 access.

## Verification

Run on the EC2 instance:

```bash
aws s3 ls
```

- **Before role attachment:** the lab returned an unable-to-locate-credentials error.
- **After role attachment:** the command returned the available S3 bucket list.

This illustrates how an EC2 instance can use temporary credentials supplied through an attached IAM role instead of storing long-term AWS access keys on the server.

## Files

- [`assets/ec2-to-s3-iam-role-architecture.png`](assets/ec2-to-s3-iam-role-architecture.png) — architecture infographic.
- [`aws-iam-ec2-s3-practical-documentation.pdf`](aws-iam-ec2-s3-practical-documentation.pdf) — step-by-step practical record.

## Security and accuracy notes

- `AmazonS3FullAccess` is broad. For real workloads, prefer a least-privilege policy scoped to the required bucket and actions.
- Do not upload AWS passwords, access keys, secret keys, `.pem` private keys, account identifiers, or other credentials.
- The EC2 root volume size and the exact custom S3 policy actions/resource ARNs must be verified against the lab account's actual configuration.
- The exercise checks existing S3 buckets; it does not document creation of a new bucket.
