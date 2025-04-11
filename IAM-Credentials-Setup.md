# IAM Credentials Setup

## Create Access Key

1. Go to the [IAM Console](https://console.aws.amazon.com/iam)
2. Select your user → **Security credentials** → **Create access key**
3. Choose CLI use case and download the `.csv` file

## Configure AWS CLI

```bash
aws configure --profile dev-profile
````

This stores credentials and config under:

~/.aws/credentials → Access keys

~/.aws/config → Region and output format

##  Use in Terraform

```hcl
provider "aws" {
  profile                 = "dev-profile"
  region                  = "us-east-1"
  shared_credentials_files = ["~/.aws/credentials"]
}

```