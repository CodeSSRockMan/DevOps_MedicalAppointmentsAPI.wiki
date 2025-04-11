<html>
<body>
<!--StartFragment--><h1 id="jenkins-ansible-pipeline---detailed-explanation" class="atx">Jenkins Ansible Pipeline - Detailed Explanation</h1>
<p>This document explains how the Jenkins pipeline automates the <strong>deployment of an application via Ansible</strong>, securely injecting credentials, accessing AWS Systems Manager parameters, and provisioning a Flask app inside a Docker container on an EC2 instance.</p>
<hr>
<h2 id="pipeline-structure" class="atx">Pipeline Structure</h2>
<pre><code class="fenced-code-block language-groovy">pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        ...
    }

    post {
        ...
    }
}</code></pre>
<ul>
<li><strong><code>agent any</code></strong>: The pipeline can execute on any available Jenkins node or agent.</li>
<li><strong><code>options { timestamps() }</code></strong>: Adds timestamps to the log output for better traceability.</li>
</ul>
<hr>
<h2 id="stages-breakdown" class="atx">Stages Breakdown</h2>
<h3 id="1-checkout" class="atx">1. Checkout</h3>
<pre><code class="fenced-code-block language-groovy">stage(&#39;Checkout&#39;) {
    steps {
        checkout scm
    }
}</code></pre>
<ul>
<li>This pulls the current state of the Git repository including the Ansible playbooks and inventory files.</li>
</ul>
<hr>
<h3 id="2-run-ansible-playbook" class="atx">2. Run Ansible Playbook</h3>
<p>This is where the actual deployment happens:</p>
<pre><code class="fenced-code-block language-groovy">withCredentials([
    sshUserPrivateKey(credentialsId: &#39;ssh-ec2-key&#39;, keyFileVariable: &#39;KEY&#39;),
    [$class: &#39;AmazonWebServicesCredentialsBinding&#39;, credentialsId: &#39;aws-credentials&#39;]
]) {
    dir(&#39;ansible&#39;) {
        sh &#39;&#39;&#39;
            echo &quot;Checking AWS identity...&quot;
            aws sts get-caller-identity

            echo &quot;Running Ansible playbook...&quot;
            ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i inventory/hosts playbook.yml --private-key $KEY
        &#39;&#39;&#39;
    }
}</code></pre>
<h3 id="credentials-binding-details" class="atx">Credentials Binding Details</h3>
<h4 id="1-ssh-key-for-ec2-access" class="atx">1. SSH Key for EC2 Access</h4>
<pre><code class="fenced-code-block language-groovy">sshUserPrivateKey(
  credentialsId: &#39;ssh-ec2-key&#39;,
  keyFileVariable: &#39;KEY&#39;
)</code></pre>
<ul>
<li>Securely injects a <strong>private SSH key</strong> into the environment variable <code>$KEY</code>.</li>
<li>Used to authenticate against the remote EC2 instance.</li>
</ul>
<h4 id="2-aws-credentials" class="atx">2. AWS Credentials</h4>
<pre><code class="fenced-code-block language-groovy">[$class: &#39;AmazonWebServicesCredentialsBinding&#39;, credentialsId: &#39;aws-credentials&#39;]</code></pre>
<ul>
<li>Provides the <code>AWS_ACCESS_KEY_ID</code> and <code>AWS_SECRET_ACCESS_KEY</code> needed by the Ansible task to query AWS SSM for DB credentials and other secrets.</li>
</ul>
<blockquote>
<p>Both types of credentials are stored securely in Jenkins&#39; Credentials Manager and <strong>never hardcoded</strong>.</p>
</blockquote>
<hr>
<h3 id="ansible-execution" class="atx">Ansible Execution</h3>
<p>Inside the <code>sh</code> block:</p>
<pre><code class="fenced-code-block language-bash">aws sts get-caller-identity</code></pre>
<ul>
<li>Verifies the pipeline&#39;s current AWS IAM identity to confirm valid credentials.</li>
</ul>
<pre><code class="fenced-code-block language-bash">ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i inventory/hosts playbook.yml --private-key $KEY</code></pre>
<ul>
<li>Disables SSH host key checking (useful for automation).</li>
<li>Executes the playbook against the EC2 host defined in <code>inventory/hosts</code>.</li>
<li>Uses the injected SSH key to connect securely.</li>
</ul>
<hr>
<h2 id="post-conditions" class="atx">Post Conditions</h2>
<pre><code class="fenced-code-block language-groovy">post {
    success {
        echo &quot;[SUCCESS] Application deployed via Ansible&quot;
    }
    failure {
        echo &quot;[FAILURE] Ansible deployment failed&quot;
    }
}</code></pre>
<ul>
<li>Notifies success or failure of the deployment process.</li>
</ul>
<hr>
<h2 id="🔐-security-andamp-best-practices" class="atx">🔐 Security &amp; Best Practices</h2>

Feature | Status
-- | --
SSH keys stored securely | ✅
AWS credentials via binding | ✅
Secrets pulled from SSM | ✅
No hardcoded credentials | ✅
Host key checking disabled | ⚠️ Only acceptable in automation


<blockquote>
<p>Consider enabling host key checking with managed fingerprints for production environments.</p>
</blockquote>
<hr>
<!--EndFragment-->
</body>
</html>