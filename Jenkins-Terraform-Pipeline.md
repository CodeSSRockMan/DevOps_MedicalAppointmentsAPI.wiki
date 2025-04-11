<html>
<body>
<!--StartFragment--><h1 id="jenkins-terraform-pipeline---detailed-explanation" class="atx">Jenkins Terraform Pipeline - Detailed Explanation</h1>
<p>This document provides an in-depth explanation of a Jenkins pipeline that automates the Terraform workflow, from initialization to apply. It also highlights <strong>how AWS credentials and Terraform Cloud tokens are securely integrated</strong> into the pipeline.</p>
<hr>
<h2 id="pipeline-structure-overview" class="atx">Pipeline Structure Overview</h2>
<pre><code class="fenced-code-block language-groovy">pipeline {
    agent any
    environment {
        TF_DIR = &#39;terraform&#39;
        PLAN_OUT = &#39;tfplan.out&#39;
        PLAN_SUMMARY = &#39;tfplan-summary.txt&#39;
    }
    ...
}</code></pre>
<ul>
<li><strong><code>agent any</code></strong>: This directive allows the pipeline to run on any available Jenkins agent.</li>
<li><strong><code>environment</code> block</strong>: Defines reusable environment variables used across multiple stages:<ul>
<li><code>TF_DIR</code>: Directory where Terraform configuration is stored.</li>
<li><code>PLAN_OUT</code>: Filename for saving Terraform plan.</li>
<li><code>PLAN_SUMMARY</code>: File to log a summary of the plan output.</li>
</ul>
</li>
</ul>
<hr>
<h2 id="secure-credentials-integration" class="atx">Secure Credentials Integration</h2>
<p>The pipeline uses <strong>Jenkins Credentials Manager</strong> with the <code>withCredentials</code> directive to inject secrets securely into shell environments. Two types of credentials are used:</p>
<h3 id="1-aws-credentials" class="atx">1. <strong>AWS Credentials</strong></h3>
<p>Used in multiple stages to authenticate Terraform with AWS.</p>
<pre><code class="fenced-code-block language-groovy">withCredentials([
  [$class: &#39;AmazonWebServicesCredentialsBinding&#39;, credentialsId: &#39;aws-credentials&#39;]
])</code></pre>
<ul>
<li><strong><code>credentialsId</code></strong>: Refers to a named AWS credential pair stored in Jenkins (usually an AWS Access Key ID and Secret Access Key).</li>
<li>Automatically sets <code>AWS_ACCESS_KEY_ID</code> and <code>AWS_SECRET_ACCESS_KEY</code> as environment variables during execution.</li>
</ul>
<h3 id="2-terraform-cloud-token" class="atx">2. <strong>Terraform Cloud Token</strong></h3>
<p>Used during the initialization stage to interact with Terraform Cloud (optional if working locally):</p>
<pre><code class="fenced-code-block language-groovy">withCredentials([
  [$class: &#39;StringBinding&#39;, credentialsId: &#39;terraform-cloud-token&#39;, variable: &#39;TERRAFORM_CLOUD_TOKEN&#39;]
])</code></pre>
<ul>
<li>Binds the Terraform Cloud API token to an environment variable <code>TERRAFORM_CLOUD_TOKEN</code>.</li>
</ul>
<blockquote>
<p><strong>No credentials are hardcoded</strong>, which significantly improves security and auditability.</p>
</blockquote>
<hr>
<h2 id="stages-explained" class="atx">Stages Explained</h2>
<h3 id="🧹-cleanup-before-checkout" class="atx">🧹 <code>Cleanup Before Checkout</code></h3>
<pre><code class="fenced-code-block language-groovy">deleteDir()</code></pre>
<ul>
<li>Cleans up the workspace to ensure a fresh start before pulling any code.</li>
</ul>
<hr>
<h3 id="checkout" class="atx"><code>Checkout</code></h3>
<pre><code class="fenced-code-block language-groovy">checkout scm</code></pre>
<ul>
<li>Pulls code from the source Git repository.</li>
</ul>
<hr>
<h3 id="terraform-init" class="atx"><code>Terraform Init</code></h3>
<pre><code class="fenced-code-block language-groovy">dir(&quot;${TF_DIR}&quot;) {
  sh &#39;&#39;&#39;
    rm -rf .terraform
    terraform init -input=false
  &#39;&#39;&#39;
}</code></pre>
<ul>
<li>Reinitializes Terraform modules and plugins.</li>
<li>Runs with AWS and (optionally) Terraform Cloud credentials.</li>
</ul>
<blockquote>
<p><code>terraform init</code> downloads required providers and configures the backend.</p>
</blockquote>
<hr>
<h3 id="terraform-validate-andamp-format" class="atx"><code>Terraform Validate &amp; Format</code></h3>
<pre><code class="fenced-code-block language-groovy">terraform fmt -check
terraform validate</code></pre>
<ul>
<li><strong><code>fmt</code></strong> ensures your code is properly formatted.</li>
<li><strong><code>validate</code></strong> checks that the configuration is syntactically correct.</li>
</ul>
<blockquote>
<p>This helps maintain clean and error-free Terraform code.</p>
</blockquote>
<hr>
<h3 id="terraform-plan" class="atx"><code>Terraform Plan</code></h3>
<pre><code class="fenced-code-block language-groovy">sh &#39;&#39;&#39;
    export TF_CLI_ARGS_plan=&quot;-input=false -lock=false -no-color&quot;
    terraform plan | tee ${PLAN_SUMMARY}
&#39;&#39;&#39;</code></pre>
<ul>
<li>Executes a dry-run of Terraform to show what changes would be made.</li>
<li><code>TF_CLI_ARGS_plan</code> disables interactive input and lock.</li>
<li>Output is stored in <code>tfplan-summary.txt</code> for audit and review.</li>
</ul>
<blockquote>
<p>AWS credentials are used here to access your real AWS infrastructure for state comparison.</p>
</blockquote>
<hr>
<h3 id="terraform-apply" class="atx"><code>Terraform Apply</code></h3>
<pre><code class="fenced-code-block language-groovy">terraform apply -auto-approve</code></pre>
<ul>
<li><p>Applies the changes defined in the plan.</p>
</li>
<li><p>Runs <strong>only if previous stages succeeded</strong>:</p>
<pre><code class="fenced-code-block language-groovy">when {
expression {
  return currentBuild.currentResult == &#39;SUCCESS&#39;
}
}</code></pre>
</li>
</ul>
<hr>
<h2 id="post-actions" class="atx">Post Actions</h2>
<pre><code class="fenced-code-block language-groovy">post {
  success {
    echo &quot;[SUCCESS] ...&quot;
  }
  failure {
    echo &quot;[FAILURE] ...&quot;
  }
  always {
    echo &quot;[FINAL] ...&quot;
    cleanWs()
  }
}</code></pre>
<ul>
<li>Displays result messages.</li>
<li>Cleans up workspace files (<code>cleanWs()</code>) after every run to save disk space and ensure clean builds.</li>
</ul>
<hr>
<h2 id="🛡️-security-andamp-best-practices" class="atx">🛡️ Security &amp; Best Practices</h2>

Best Practice | Implemented
-- | --
Secrets stored in Jenkins | ✅
withCredentials usage | ✅
Separate plan/apply stages | ✅
Conditionals for apply | ✅
Output logging (summary file) | ✅
Code formatting and validation | ✅


<hr>
<h2 id="" class="atx"></h2>
<!--EndFragment-->
</body>
</html>