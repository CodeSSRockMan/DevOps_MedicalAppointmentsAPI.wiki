<html>
<body>
<!--StartFragment--><h1 id="ansible-deployment---complete-technical-documentation" class="atx">Ansible Deployment - Complete Technical Documentation</h1>
<p>This document outlines the full configuration and logic of the Ansible automation process for deploying a Flask application on an EC2 instance using Docker. It includes secrets management via AWS SSM and database initialization via SQL script.</p>
<hr>
<h2 id="directory-structure" class="atx">Directory Structure</h2>
<pre><code class="fenced-code-block">ansible/
├── files/
│   └── create_db.sql
├── inventory/
│   └── hosts
├── playbook.yml
├── tasks/
│   ├── deploy_app.yml
│   ├── fetch_ssm_params.yml
│   └── setup_packages.yml</code></pre>
<hr>
<h2 id="overall-flow" class="atx">Overall Flow</h2>
<ol>
<li><strong>Install system packages</strong> (Docker, AWS CLI, Python tools)</li>
<li><strong>Fetch secrets from AWS SSM</strong> (DB credentials, host, etc.)</li>
<li><strong>Clone and deploy the application</strong> using Docker and Git</li>
<li><strong>Initialize the database</strong> using SQL schema</li>
<li><strong>Run the app inside a Docker container</strong></li>
</ol>
<hr>
<h2 id="playbookyml" class="atx">playbook.yml</h2>
<p>This is the main Ansible entrypoint:</p>
<pre><code class="fenced-code-block language-yaml">- name: Deploy Flask App with Docker
  hosts: web
  become: yes
  vars:
    app_repo: &quot;https://github.com/Hernan3scobar/DevOps_MedicalAppointmentsAPI&quot;
    app_dir: &quot;/opt/app&quot;
    docker_image_name: &quot;medical_flask_app&quot;
    docker_container_name: &quot;medical_container&quot;
    env_file_path: &quot;/opt/app/.env&quot;
    aws_region: &quot;us-east-1&quot;
  tasks:
    - import_tasks: tasks/setup_packages.yml
    - import_tasks: tasks/fetch_ssm_params.yml
    - import_tasks: tasks/deploy_app.yml</code></pre>
<hr>
<h2 id="task-1-setup_packagesyml" class="atx">Task 1: setup_packages.yml</h2>
<p>Installs all the base system requirements:</p>
<pre><code class="fenced-code-block language-yaml">- name: Install required system packages
  apt:
    name: [ &quot;docker.io&quot;, &quot;python3-pip&quot;, &quot;git&quot;, &quot;awscli&quot;, &quot;mysql-client&quot; ]
    state: present
    update_cache: yes

- name: Ensure Docker service is running
  service:
    name: docker
    state: started
    enabled: true

- name: Install Docker SDK for Python
  pip:
    name: docker
    executable: pip3</code></pre>
<blockquote>
<p><em>Ensures the instance has all tools to deploy and manage containers.</em></p>
</blockquote>
<hr>
<h2 id="task-2-fetch_ssm_paramsyml" class="atx">Task 2: fetch_ssm_params.yml</h2>
<p>Securely fetches environment variables and secrets from AWS Systems Manager Parameter Store:</p>
<pre><code class="fenced-code-block language-yaml">- name: Fetch DATABASE_URL from SSM
  command: aws ssm get-parameter --name &quot;/rds/mysql/db_url&quot; --with-decryption ...
  register: db_url_result

- name: Set fact - DATABASE_URL
  set_fact:
    DATABASE_URL: &quot;{{ db_url_result.stdout }}&quot;</code></pre>
<blockquote>
<p><em>This avoids hardcoding sensitive data like database host, username, and password.</em></p>
</blockquote>
<hr>
<h2 id="task-3-deploy_appyml" class="atx">Task 3: deploy_app.yml</h2>
<p>This is where the actual application gets deployed:</p>
<pre><code class="fenced-code-block language-yaml">- name: Create .env file for Flask app
  copy:
    dest: &quot;{{ env_file_path }}&quot;
    content: |
      DATABASE_URL={{ DATABASE_URL }}
      DEBUG=True

- name: Clone the repository
  git:
    repo: &quot;{{ app_repo }}&quot;
    dest: &quot;{{ app_dir }}&quot;
    version: master
    force: yes

- name: Copy SQL schema to EC2
  copy:
    src: files/create_db.sql
    dest: &quot;{{ app_dir }}/create_db.sql&quot;

- name: Execute SQL to create DB and tables
  shell: &gt;
    mysql -h &quot;{{ rds_host }}&quot; -u &quot;{{ rds_user }}&quot; -p&quot;{{ rds_password }}&quot; &lt; {{ app_dir }}/create_db.sql</code></pre>
<p>Then it builds and runs the Docker container:</p>
<pre><code class="fenced-code-block language-yaml">- name: Build Docker image
  docker_image:
    name: &quot;{{ docker_image_name }}&quot;
    source: build
    build:
      path: &quot;{{ app_dir }}&quot;

- name: Run Docker container
  docker_container:
    name: &quot;{{ docker_container_name }}&quot;
    image: &quot;{{ docker_image_name }}&quot;
    state: started
    restart_policy: always
    ports:
      - &quot;80:5000&quot;
    env_file: &quot;{{ env_file_path }}&quot;</code></pre>
<hr>
<h2 id="why-this-flow" class="atx">Why this Flow?</h2>
<ul>
<li>Secrets are fetched <strong>dynamically</strong> during deployment.</li>
<li>Docker ensures <strong>repeatability and portability</strong>.</li>
<li>Cloning from Git guarantees the latest version is deployed.</li>
<li>Initialization with SQL script makes the system <strong>fully automated</strong>.</li>
</ul>
<hr>
<h2 id="security-considerations" class="atx">Security Considerations</h2>

Feature | Status
-- | --
Secrets in SSM | ✅
No hardcoded credentials | ✅
Docker secured via service + systemd | ✅
SSH restricted by inventory | 🔒 configurable


<hr>
<h2 id="summary" class="atx">Summary</h2>
<p>This Ansible workflow cleanly automates the full lifecycle of deployment:</p>
<ul>
<li>Provisioning (packages, services)</li>
<li>Secret retrieval</li>
<li>Application deployment</li>
<li>Dockerization</li>
<li>Database setup</li>
</ul>
<p>It adheres to good security practices, leverages modular task separation, and is easily extendable.</p>
<hr>
<!--EndFragment-->
</body>
</html>