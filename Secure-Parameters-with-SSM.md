# Secure Parameters with AWS SSM

## Create Parameter

| Field    | Value                    |
|----------|--------------------------|
| Name     | `/rds/mysql/password`    |
| Type     | `SecureString`           |
| KMS Key  | `alias/aws/ssm`          |

## From CLI

```bash
aws ssm put-parameter --name "/rds/mysql/password" --type "SecureString" --value "MyS3cureP@ssw0rd!" --region us-east-1
