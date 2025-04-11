# Secure Parameters with AWS SSM

Storing sensitive data like database passwords in plain text is insecure. AWS SSM Parameter Store allows you to store such secrets as encrypted strings, which can be safely retrieved by applications (e.g., Terraform, Ansible, or Flask).

## Create Parameter

| Field    | Value                    |
|----------|--------------------------|
| Name     | `/rds/mysql/password`    |
| Type     | `SecureString`           |
| KMS Key  | `alias/aws/ssm`          |

## From CLI

```bash
aws ssm put-parameter \
  --name "/rds/mysql/password" \
  --type "SecureString" \
  --value "MyS3cureP@ssw0rd!" \
  --region us-east-1
