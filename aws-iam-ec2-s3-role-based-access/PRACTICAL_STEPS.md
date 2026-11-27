# AWS Practical: IAM, EC2 and S3

This file records the console workflow from the 25 November 2026 hands-on session. It focuses on what was performed, in sequence.

> **Scope note:** This practical demonstrates IAM user/group/policy setup, EC2 instance launch, and EC2-to-S3 access using an IAM role. It does not document a VPC build from scratch. The VPC and subnet were selected during the EC2 launch workflow.

## 1. Sign in as the root user

1. Open the AWS Management Console.
2. Choose **Root user**.
3. Enter the registered email address and password.
4. Complete authentication.
5. Search for **IAM** and open the service.

## 2. Create the first IAM user: user1

1. In IAM, open **Users** and choose **Create user**.
2. Enter the username `user1`.
3. Configure AWS Management Console access and set a password.
4. In this exercise, clear the option requiring a password reset at the next sign-in.
5. Create the user.
6. Open the user details and copy the AWS console sign-in URL.
7. Open an Incognito browser window, paste the URL, and sign in as `user1`.

## 3. Check and grant EC2 access

1. While signed in as `user1`, open **EC2** and try to access the dashboard.
2. The initial attempt returned **Access Denied**, because the user did not yet have the required EC2 permission.
3. Return to the root-user session and navigate to **IAM → Users → user1 → Permissions**.
4. Choose **Add permissions → Attach policies directly**.
5. Search for and select `AmazonEC2FullAccess`.
6. Add the permission.
7. Return to the `user1` session, refresh the console, and verify EC2 access.

## 4. Launch the EC2 instance as user1

1. Open **EC2 → Instances → Launch instance**.
2. Set the instance name to `user_server_Merlin`.
3. Select **Amazon Linux 2023**, 64-bit architecture.
4. Select instance type `t3.micro`.
5. Create or select a key pair and download the private key securely.
6. Configure the selected VPC and subnet.
7. Configure the security group with the SSH inbound rule used in the lab.
8. Configure the root EBS volume and storage type as shown in the console.
9. Review the configuration and choose **Launch instance**.
10. Open **Instances** and verify that `user_server_Merlin` reaches the **Running** state.

The source practical record does not state the key-pair name or final root-volume size, so those values are intentionally not guessed here.

## 5. Check existing S3 buckets in the root account

1. Return to the root-user session.
2. Search for and open **S3**.
3. Open **General purpose buckets**.
4. Review the existing bucket list. The instructor's demonstration account showed two buckets at this point.

This is an inspection of existing buckets; this sequence does not create a new bucket.

## 6. Create an IAM group and add user1

1. In IAM, open **User groups**.
2. Choose **Create group**.
3. Enter group name `Server_team`.
4. In the user-selection area, find and select `user1`.
5. Review the group name and selected user, then create the group.

## 7. Create the custom S3 policy

1. In IAM, open **Policies → Create policy**.
2. Choose the **Visual editor**.
3. Under service selection, search for and select **S3**.
4. Choose the **Allow** effect.
5. Select the S3 actions and resource scope used in the training console.
6. Review the policy, continue, and create it with the name `custom_policy_merlin`.

**Accuracy note:** The exact S3 action list and resource ARNs are not visible in the practical record. Confirm them from the policy in the AWS account rather than assuming a policy definition.

## 8. Create the second IAM user: user2

1. In IAM, open **Users → Create user**.
2. Enter username `user2`.
3. Enable AWS Management Console access and configure the console password.
4. Continue through the permission workflow.
5. Select the custom S3 policy created for the exercise where applicable, and review the permission selection.
6. Create the user and retain the sign-in URL and initial password securely.

The practical record identifies `user2` as the storage user. Verify the final attached policy in IAM before treating the access configuration as complete.

## 9. Create the IAM role for EC2-to-S3 access

1. In IAM, open **Roles → Create role**.
2. Select **AWS service** as the trusted entity type.
3. Select **EC2** as the use case.
4. Continue to permissions.
5. Search for and select `AmazonS3FullAccess`.
6. Enter role name `Custom_EC2_to_S3`.
7. Review the EC2 trusted entity and attached S3 policy, then create the role.

## 10. Test S3 access from EC2 before attaching the role

1. Open **EC2 → Instances** and select `user_server_Merlin`.
2. Choose **Connect → EC2 Instance Connect** and connect through the browser terminal.
3. Run:

   ```bash
   sudo -i
   aws s3 ls
   ```

4. Before the role was attached, the command returned an error indicating that credentials could not be located.

## 11. Attach the IAM role to the EC2 instance

1. Return to **EC2 → Instances** and select `user_server_Merlin`.
2. Choose **Actions → Security → Modify IAM role**.
3. Select `Custom_EC2_to_S3` from the IAM role dropdown.
4. Choose **Update IAM role**.
5. Check the instance details and confirm that the role is attached.

## 12. Retest S3 access

1. Reconnect to the instance using **EC2 Instance Connect**.
2. Run:

   ```bash
   sudo -i
   aws s3 ls
   ```

3. After the role was attached, the command returned the available S3 bucket list.

## Result

The practical demonstrated the change between the two tests:

| Test | Observed result |
|---|---|
| Before attaching `Custom_EC2_to_S3` | Unable to locate credentials |
| After attaching `Custom_EC2_to_S3` | S3 bucket list returned |

The EC2 instance used the attached IAM role to obtain temporary credentials for the S3 request. No long-term access keys needed to be stored on the instance.

## Security notes

- `AmazonS3FullAccess` grants broad S3 permissions. It was used in this lab; production workloads should use least-privilege policies scoped to the required bucket and actions.
- Do not commit passwords, AWS access keys, secret keys, private key files (`.pem`), account identifiers, or other credentials.
- The role-based EC2-to-S3 architecture is shown in [the architecture diagram](assets/ec2-to-s3-iam-role-architecture.svg).
