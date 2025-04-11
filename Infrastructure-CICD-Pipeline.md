# Infrastructure CI/CD: Jenkins-Driven Terraform with Remote State in Terraform Cloud


This guide explains how to run Terraform entirely from Jenkins using local execution, while storing the Terraform state remotely in Terraform Cloud. Terraform Cloud is **not used to run plans or applies** — only to store and manage the `.tfstate` file. All provisioning is handled from Jenkins.

## Steps

### 1. Configure Terraform Cloud Workspace

Go to [https://app.terraform.io/](https://app.terraform.io/)

- **Log in** or **sign up** for a Terraform Cloud account.
  
- Once logged in, **create or select an organization**.
  
- In the organization dashboard, click **"New Workspace"**.
  
- Choose **"Version Control Workflow"** (if connecting to a GitHub repo) or **"CLI-Driven Workflow"** (for CLI-based init/apply like with Jenkins).
  
- If you're using **CLI-Driven Workflow**, enter a **workspace name** and click **Create workspace**.
  

After creation:

- Go to **"Settings > General"** for the workspace.
  
- Under **"Execution Mode"**, select **"Local"**.
  
- Ensure **"Allow state unlock"** is enabled (found under Settings > General).
  
- Save changes.
  

This setup ensures that Terraform state is stored remotely, but all operations (`plan`, `apply`) are done from Jenkins locally

### 2. Create `backend.tf` in Terraform Root Directory

To store the state remotely in Terraform Cloud while running everything locally, add a `backend.tf` file like this:

```hcl
terraform {
  backend "remote" {
    hostname = "app.terraform.io"
    organization = "your-org"

    workspaces {
      name = "your-workspace-name"
    }
  }
}
```

Replace `"your-org"` and `"your-workspace-name"` with your actual Terraform Cloud organization and workspace.

### 3. Configure AWS Credentials in Jenkins

In the Jenkins UI:

- Go to **Manage Jenkins > Credentials**
- Add **Amazon Web Services Credentials**
- Set the ID, example: `aws-credentials`

Also add your **Terraform Cloud API Token** as **Secret Text**:

- example: ID: `terraform-cloud-token`

### 4. Jenkinsfile Snippets for Credential Binding

##### In this pipeline, we use **two different credential bindings** for specific stages:

#### For `terraform init`

```groovy
withCredentials([
  [$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-credentials'],
  [$class: 'StringBinding', credentialsId: 'terraform-cloud-token', variable: 'TERRAFORM_CLOUD_TOKEN']
])
```

This stage requires both:

- **AWS credentials**: to initialize the AWS provider block.
- **Terraform Cloud token**: to authenticate with the remote backend (Terraform Cloud), retrieve state, and initialize the connection with your workspace.

#### For `terraform plan` and `terraform apply`

```groovy
withCredentials([
  [$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-credentials']
])
```

These stages only interact with AWS, and do **not** require access to Terraform Cloud directly. Terraform already knows where the state is stored from the `init` step, so these stages simply read and write to the backend without needing further API authentication.

### 5. Key Pipeline Logic

- A `terraform init` configured with the remote backend (Terraform Cloud) but executed locally
- A `terraform plan` and `terraform apply` both executed from Jenkins
- Terraform Cloud is only used to store and visualize state — not to execute infrastructure changes

### 6. Required Jenkins Plugins

Before running the pipeline, ensure the following Jenkins plugins are installed:

- **Pipeline**: Allows defining jobs as code (`Jenkinsfile`)
- **AWS Credentials**: Enables AWS IAM credential binding
- **GitHub Integration Plugin**: For connecting repositories and triggering builds via webhooks
- **AnsiColor Plugin** (optional): To format Terraform CLI output color in Jenkins logs
- **Credentials Binding Plugin**: To securely pass secrets and API tokens

To install them:

1. Go to **Manage Jenkins > Plugin Manager**
2. Search and install the listed plugins
3. Restart Jenkins if prompted (recomended to do)

### 7. GitHub Webhook Integration

To enable automatic triggering of the Jenkins pipeline on code changes:

1. Go to your repository on **GitHub**
  
2. Navigate to **Settings > Webhooks**
  
3. Click **“Add webhook”**
  
4. Configure the webhook with the following settings:
  
  - **Payload URL**: `http://your-jenkins-url/github-webhook/`  
    *This URL is crucial. Ideally, it should point to a publicly accessible Jenkins instance. In this educational lab project, we established connectivity using a tunneling service (e.g., Cloudflared, Ngrok, or similar). Alternatively, you can expose Jenkins by:*
    
    - *Mapping a public IP and configuring port forwarding on your router*
      
    - *Deploying Jenkins on a free-tier EC2 instance within AWS*.
      
  - **Content type**: `application/json`
    
  - **Secret**: (Optional but recommended for added security)
    
5. Under **“Which events would you like to trigger this webhook? (or similar)”**, select:
  
  - **“Just the push event (or similar)”**, or also enable pull request events if needed.
6. Click **Save webhook**
  

In Jenkins:

- Make sure your pipeline is set to **"GitHub hook trigger for GITScm polling"** under **Build Triggers**
- The repository should be configured with proper GitHub credentials