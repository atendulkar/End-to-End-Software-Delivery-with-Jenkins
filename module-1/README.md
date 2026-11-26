
# Module 1 – Jenkins Fundamentals & Setup

**Course:** End-to-End Software Delivery with Jenkins

**Level:** Beginner

**Duration:** 3 Hours

**Learning Mode:** Theory + Hands-on

---

# 1. Learning Objectives

By the end of this module, learners will be able to:

1. Explain CI, CD and the role of Jenkins in DevOps.
2. Understand Jenkins architecture and its components.
3. Explain Jenkins Controller and Agent concepts.
4. Install Jenkins using Docker.
5. Configure Jenkins and install essential plugins.
6. Navigate the Jenkins dashboard.
7. Create and configure a Freestyle Job.
8. Execute a build and analyze build logs.

---

# 2. Module Agenda

| Topic | Duration |
|---|---:|
| Introduction to Jenkins and CI/CD | 25 min |
| Jenkins Architecture | 25 min |
| Jenkins Installation Using Docker | 35 min |
| Initial Configuration and Plugins | 25 min |
| Jenkins Dashboard and Job Management | 20 min |
| First Freestyle Job | 35 min |
| Hands-on Exercise and Recap | 15 min |
| **Total** | **180 min** |

---

# Part 1 – Introduction to Jenkins

## 3. What is Jenkins?
<img width="2500" height="1406" alt="jenkins" src="https://github.com/user-attachments/assets/dd2703d5-4f96-4957-ad0a-24fc0be108b2" />

Jenkins is an open-source automation server used to automate software development workflows.

It helps development and DevOps teams automate activities such as:

- Building applications.
- Running unit tests.
- Performing code quality checks.
- Packaging applications.
- Building Docker images.
- Deploying applications.
- Executing scheduled tasks.

Jenkins is widely used to implement Continuous Integration and Continuous Delivery (CI/CD).

### Example

Imagine a developer pushes Python application code to GitHub.

Without Jenkins, someone may need to manually:

1. Download the source code.
2. Install dependencies.
3. Run application tests.
4. Build a Docker image.
5. Push the image to Docker Hub.
6. Deploy the application.

With Jenkins, these activities can be automated and executed whenever code changes.

## 4. Why Do We Need Jenkins?

Problems with manual software delivery:

- Repetitive manual activities.
- Human errors during deployment.
- Slow release cycles.
- Inconsistent build environments.
- Difficulties tracking build history.
- Delayed feedback to developers.

Jenkins helps solve these problems through automation.

### Benefits of Jenkins

| Benefit | Explanation |
|---|---|
| Automation | Automates repetitive development tasks |
| Faster Delivery | Reduces manual build and deployment effort |
| Integration | Integrates with GitHub, Docker and testing tools |
| Visibility | Provides build history and execution logs |
| Extensibility | Supports many plugins |
| Scalability | Supports distributed builds using agents |
| Pipeline as Code | Stores automation workflows in Git |

## 5. What is CI/CD?

CI/CD is a collection of software development practices that helps teams build, test and deliver software reliably.

### 5.1 Continuous Integration (CI)

Continuous Integration is the practice of frequently merging developers' code changes into a shared repository and automatically validating those changes.

Example workflow:

1. Developer pushes code to GitHub.
2. Jenkins detects the change.
3. Jenkins downloads the source code.
4. Jenkins builds the application.
5. Jenkins executes tests.
6. Jenkins reports the build result.

### 5.2 Continuous Delivery

Continuous Delivery extends CI by preparing validated application changes for release.

The application is automatically built, tested and packaged, and is ready for deployment. Production release may still require manual approval.

### 5.3 Continuous Deployment

Continuous Deployment takes automation further by automatically releasing every change that passes the required checks into production.

### CI vs Continuous Delivery vs Continuous Deployment

| Practice | Workflow |
|---|---|
| CI | Code → Build → Test |
| Continuous Delivery | Code → Build → Test → Package → Ready for Release |
| Continuous Deployment | Code → Build → Test → Package → Automatic Production Deployment |

### Example: Jenkins CI/CD Workflow

```text
Developer Commits Code
        |
        v
Push Code to GitHub
        |
        v
Jenkins Triggers Job
        |
        v
Checkout Source Code
        |
        v
Build Application
        |
        v
Run Automated Tests
        |
        v
Package Application
        |
        v
Deploy Application
```

## 6. What is Jenkins Used For?

Common Jenkins use cases:

| Use Case | Example |
|---|---|
| Application Build | Build Python, Java or Node.js applications |
| Testing | Execute unit and integration tests |
| Docker Automation | Build and push Docker images |
| Deployment | Deploy applications to servers |
| Infrastructure Automation | Execute infrastructure scripts |
| Scheduled Tasks | Run jobs using cron schedules |
| Code Quality | Integrate SonarQube |
| Notifications | Send build results to Slack or email |

## 7. Jenkins Ecosystem

Jenkins integrates with many tools used in the DevOps ecosystem.

| Category | Tools |
|---|---|
| Version Control | Git, GitHub, GitLab |
| Build Tools | Maven, Gradle, npm |
| Programming | Python, Java, Node.js |
| Containerization | Docker |
| Container Orchestration | Kubernetes |
| Code Quality | SonarQube |
| Artifact Repository | Nexus, JFrog Artifactory |
| Cloud Platforms | AWS, Azure, GCP |
| Notifications | Slack, Email |

---

# Part 2 – Jenkins Architecture

## 8. Jenkins Architecture Overview

Jenkins follows a Controller-Agent architecture.

Main components:

- Jenkins Controller
- Jenkins Agents
- Jobs
- Builds
- Plugins
- Workspaces
- Executors

### 8.1 Jenkins Controller

The Jenkins Controller is the central component responsible for managing the Jenkins environment.

Responsibilities:

- Provides the Jenkins web interface.
- Manages job configurations.
- Schedules builds.
- Manages plugins.
- Stores build history.
- Manages credentials.
- Coordinates agents.

**Example:** When a user clicks Build Now, the controller schedules the build and determines where it should execute.

### 8.2 Jenkins Agent

A Jenkins Agent is a machine or execution environment that runs build tasks assigned by the controller.

Responsibilities:

- Executes build steps.
- Runs tests.
- Builds applications.
- Executes scripts.
- Produces build artifacts.

Agents allow teams to distribute workloads across multiple machines.

### 8.3 Controller vs Agent

| Feature | Controller | Agent |
|---|---|---|
| Main Purpose | Central management | Execute builds |
| UI | Hosts Jenkins UI | No central UI |
| Job Scheduling | Yes | No |
| Build Execution | Possible, but not recommended for production workloads | Yes |
| Build Workspace | Can have one | Has its own |
| Scalability | Central coordination | Horizontal execution capacity |

**Important:** For production environments, avoid executing application builds on the built-in controller node. Use dedicated agents.

## 9. Important Jenkins Terminology

| Term | Meaning |
|---|---|
| Job | A configured automation task |
| Build | One execution of a job |
| Workspace | Directory where a job operates |
| Executor | A slot that can execute a build |
| Plugin | Extension that adds functionality |
| Pipeline | A sequence of automated stages |
| Jenkinsfile | File defining a pipeline |
| Build Trigger | Event that starts a build |
| Artifact | Output generated by a build |
| Console Output | Logs generated during execution |

### 9.1 What is a Jenkins Job?

A Jenkins Job is a configuration that defines what Jenkins should execute.

Examples:

- Build a Python application.
- Run a shell script.
- Execute unit tests.
- Build a Docker image.
- Deploy an application.

### 9.2 What is a Jenkins Build?

A build represents one execution of a Jenkins job.

Example:

```text
Job Name: Flask-Build

Build #1: First execution
Build #2: Second execution
Build #3: Third execution
```

Each build has its own status and console logs.

### 9.3 What is a Jenkins Workspace?

The workspace is the directory where Jenkins checks out source code and executes job steps.

Example:

```text
/var/jenkins_home/workspace/
    |
    |-- Flask-Build/
    |     |-- app.py
    |     |-- requirements.txt
    |     |-- Dockerfile
    |
    |-- Java-Build/
          |-- pom.xml
          |-- src/
```

The actual workspace path depends on the Jenkins installation and job configuration.

---

# Part 3 – Jenkins Installation Using Docker

## 10. Installation Prerequisites

Before installing Jenkins, learners should have:

- Docker Desktop or Docker Engine.
- Git.
- A web browser.
- Basic Linux command-line knowledge.
- Basic understanding of Docker images and containers.

### Recommended Learning Environment

| Component | Recommendation |
|---|---|
| Operating System | Windows, macOS or Linux |
| RAM | 8 GB minimum recommended |
| Docker | Docker Desktop or Docker Engine |
| CPU | 2 or more cores |
| Browser | Chrome, Firefox or Edge |
| Jenkins | Official Jenkins LTS image |

## 11. Why Install Jenkins Using Docker?

Traditional installation involves installing Java, configuring Jenkins packages and managing dependencies.

Docker makes Jenkins installation easier by packaging the application and its runtime environment into a container.

Benefits:

- Easy installation.
- Consistent environment.
- Simplified upgrades.
- Portable setup.
- Easy cleanup.
- Persistent Jenkins configuration through volumes.

## 12. Jenkins Docker Architecture

Our setup will use:

- Jenkins Docker image.
- Jenkins container.
- Port mapping.
- Persistent Docker volume.

### Step 1: Verify Docker Installation

Open your terminal and execute:

```bash
docker --version
```

Check whether Docker is running:

```bash
docker ps
```

Check Docker information:

```bash
docker info
```

### Step 2: Pull Jenkins LTS Image

```bash
docker pull jenkins/jenkins:lts
```

This downloads the official Jenkins LTS image.

### Step 3: Create a Docker Volume

We need persistent storage for Jenkins configuration and data.

```bash
docker volume create jenkins_home
```

Why do we need this?

Without persistent storage, deleting the Jenkins container could result in losing its configuration and job data.

The volume stores:

- Jenkins configuration.
- Installed plugins.
- Job configurations.
- Build history.
- Credentials and other Jenkins data.

### Step 4: Run Jenkins Container

Execute:

```bash
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  --restart unless-stopped \
  jenkins/jenkins:lts
```

Explanation:

| Parameter | Purpose |
|---|---|
| `-d` | Runs container in background |
| `--name jenkins` | Assigns container name |
| `-p 8080:8080` | Maps Jenkins web port |
| `-p 50000:50000` | Exposes the inbound agent port |
| `-v` | Mounts persistent volume |
| `--restart` | Configures restart behavior |
| `jenkins/jenkins:lts` | Jenkins image |

**Note:** Port 50000 is not required for every agent configuration. Agents can also connect through other supported methods, including WebSocket.

### Step 5: Verify Jenkins Container

```bash
docker ps
```

Expected output should show the Jenkins container in a running state.

### Step 6: Access Jenkins UI

Open your browser:

```text
http://localhost:8080
```

You should see the Jenkins initial setup screen.

---

# Part 4 – Jenkins Initial Configuration

## 13. Jenkins Initial Configuration

### Step 1: Retrieve Initial Administrator Password

Execute:

```bash
docker exec jenkins \
  cat /var/jenkins_home/secrets/initialAdminPassword
```

Copy the generated password.

### Step 2: Unlock Jenkins

Paste the password into the Unlock Jenkins screen.

### Step 3: Install Suggested Plugins

Select:

**Install suggested plugins**

Jenkins will install commonly used plugins.

### Step 4: Create Administrator Account

Enter:

- Username
- Password
- Full name
- Email address

For a shared or production environment, use an individual account and a strong unique password.

### Step 5: Configure Jenkins URL

For local learning, the default URL is generally:

```text
http://localhost:8080/
```

Complete the setup.

**Installation Complete!**

You should now be able to access the Jenkins dashboard.

---

# Part 5 – Jenkins Dashboard & Plugins

## 14. Understanding the Jenkins Dashboard

Important dashboard components:

| Component | Description |
|---|---|
| New Item | Create Jenkins jobs |
| Build Queue | Displays pending builds |
| Build Executor Status | Displays executing builds |
| Manage Jenkins | Jenkins administration |
| People | Displays users |
| Build History | Displays previous builds |
| Credentials | Manage secrets and authentication |
| Nodes | Manage Jenkins agents |

### 14.1 Manage Jenkins

The Manage Jenkins section allows administrators to configure:

- System configuration.
- Plugins.
- Tools.
- Security.
- Credentials.
- Nodes and clouds.
- System logs.

### 14.2 What are Jenkins Plugins?

Plugins extend Jenkins functionality.

Examples:

| Plugin | Purpose |
|---|---|
| Git Plugin | Git source control integration |
| GitHub Plugin | GitHub integration |
| Pipeline Plugin | Pipeline support |
| Docker Pipeline | Docker operations in pipelines |
| Credentials Binding | Secure credential injection |
| Workspace Cleanup | Workspace cleanup |
| Email Extension | Email notifications |

**Hands-on:**

Navigate to:

```text
Manage Jenkins → Plugins
```

Explore the installed plugins and available updates.

Do not install every plugin unnecessarily. Add only the plugins required for your use case.

---

# Part 6 – Your First Jenkins Freestyle Job

## 15. What is a Freestyle Job?

A Freestyle Job is one of the simplest ways to create automation in Jenkins.

It allows users to configure:

- Source Code Management.
- Build Triggers.
- Build Environment.
- Build Steps.
- Post-build Actions.

It is configured through the Jenkins UI rather than defining the entire workflow in a Jenkinsfile.

## 16. Hands-on: Create Your First Job

**Objective:** Create a Jenkins job that executes basic Linux shell commands.

### Step 1: Create a New Job

1. Open Jenkins Dashboard.
2. Click New Item.
3. Enter job name:

```text
First-Jenkins-Job
```

4. Select Freestyle Project.
5. Click OK.

### Step 2: Configure the Job

Under the General section, provide a description:

```text
My first Jenkins Freestyle Job.
This job executes basic Linux shell commands.
```

### Step 3: Configure Build Steps

Scroll to Build Steps.

Click:

**Add build step → Execute Shell**

Add the following commands:

```bash
echo "================================"
echo "Welcome to Jenkins Automation"
echo "================================"

echo "Current Date:"
date

echo "Current User:"
whoami

echo "Current Directory:"
pwd

echo "Listing Files:"
ls -la

echo "Jenkins Build Number:"
echo $BUILD_NUMBER

echo "Jenkins Job Name:"
echo $JOB_NAME

echo "Build Completed Successfully!"
```

### Step 4: Save the Job

Click Save.

### Step 5: Execute the Job

Click:

**Build Now**

Jenkins should execute the shell commands.

### Step 6: View Build Output

Navigate to:

```text
Build History → Build Number → Console Output
```

Expected output:

```text
================================
Welcome to Jenkins Automation
================================

Current Date:
Thu Nov 26 ...

Current User:
jenkins

Current Directory:
/var/jenkins_home/workspace/First-Jenkins-Job

Jenkins Build Number:
1

Jenkins Job Name:
First-Jenkins-Job

Build Completed Successfully!
```

The exact date, directory and username may differ depending on the execution environment.

**Expected Result:** First Jenkins build successful!

---

# Part 7 – Understanding Jenkins Job Execution

## 17. What Happens When We Click Build Now?

When a user clicks Build Now, Jenkins performs a sequence of activities.

```text
1. User clicks Build Now
          |
          v
2. Jenkins Controller
   Schedules the build
          |
          v
3. Executor
   Starts executing the job
          |
          v
4. Workspace
   Prepares the job directory
          |
          v
5. Build Steps
   Executes configured shell commands
          |
          v
6. Build Result
   Records success or failure
          |
          v
7. Console Output
   Displays execution logs
```

## 18. Understanding Jenkins Environment Variables

Jenkins automatically provides environment variables that can be accessed during job execution.

Commonly used variables:

| Variable | Description |
|---|---|
| `BUILD_NUMBER` | Current build number |
| `BUILD_ID` | Build identifier |
| `JOB_NAME` | Jenkins job name |
| `WORKSPACE` | Workspace directory |
| `BUILD_URL` | URL of the current build |
| `JENKINS_URL` | Jenkins base URL |
| `NODE_NAME` | Name of the executing node |

### Hands-on Exercise

Modify your first Freestyle Job and add:

```bash
echo "Job Name: $JOB_NAME"
echo "Build Number: $BUILD_NUMBER"
echo "Workspace: $WORKSPACE"
echo "Build URL: $BUILD_URL"
echo "Node Name: $NODE_NAME"
```

Run the job again and inspect the Console Output.

**Learning Point:** Jenkins environment variables help us create dynamic automation scripts without hardcoding job names, workspace paths or build numbers.

---

# Part 8 – Troubleshooting Jenkins

## 19. Common Installation Issues

| Problem | Possible Reason | What to Check |
|---|---|---|
| Jenkins page not opening | Container not running | `docker ps -a` |
| Port 8080 unavailable | Port already occupied | Check port usage |
| Initial password not found | Container not initialized | Check container logs |
| Jenkins keeps restarting | Resource or configuration issue | `docker logs jenkins` |
| Permission denied | Volume permission issue | Check volume ownership |
| Plugin installation fails | Network or update center issue | Check connectivity and logs |

### Useful Docker Commands

Check running containers:

```bash
docker ps
```

View all containers:

```bash
docker ps -a
```

View Jenkins logs:

```bash
docker logs jenkins
```

Follow Jenkins logs:

```bash
docker logs -f jenkins
```

Stop Jenkins:

```bash
docker stop jenkins
```

Start Jenkins:

```bash
docker start jenkins
```

Restart Jenkins:

```bash
docker restart jenkins
```

Inspect Jenkins volume:

```bash
docker volume inspect jenkins_home
```

**Important:** Do not use `docker rm -v` or remove the `jenkins_home` volume during normal container recreation unless you intentionally want to delete Jenkins data. Container lifecycle and persistent data lifecycle are different.

---

# Part 9 – Optional: Docker Compose Installation

## 20. Jenkins Installation Using Docker Compose

For learners who want to understand a more reusable setup, introduce Docker Compose.

Create a file named:

`docker-compose.yml`

```yaml
services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins
    restart: unless-stopped

    ports:
      - "8080:8080"
      - "50000:50000"

    volumes:
      - jenkins_home:/var/jenkins_home

volumes:
  jenkins_home:
```

### Start Jenkins

```bash
docker compose up -d
```

### Check Container Status

```bash
docker compose ps
```

### View Logs

```bash
docker compose logs -f jenkins
```

### Stop the Service

```bash
docker compose down
```

The named volume remains available after `docker compose down`.

---

# Part 10 – Module 1 Practical Exercises

## 21. Learner Lab Exercises

Complete the following exercises:

- [ ] Verify Docker installation and version.
- [ ] Pull the official Jenkins LTS image.
- [ ] Create a persistent Jenkins volume.
- [ ] Run Jenkins using Docker.
- [ ] Access Jenkins on port 8080.
- [ ] Complete initial Jenkins configuration.
- [ ] Explore Manage Jenkins and Plugins.
- [ ] Create a Freestyle Job.
- [ ] Execute Linux shell commands.
- [ ] Display Jenkins environment variables.
- [ ] Inspect Console Output.
- [ ] Stop and restart Jenkins and verify data persistence.

## 22. Additional Challenge: Create a Second Freestyle Job

Create another job named:

`System-Information`

Configure it to display:

```bash
echo "Operating System Information"
uname -a

echo "Disk Usage"
df -h

echo "Memory Information"
free -h

echo "Current Date"
date

echo "Hostname"
hostname

echo "Jenkins Build Number"
echo $BUILD_NUMBER
```

**Expected Outcome:** Learners should be able to execute system commands through Jenkins and understand how Jenkins runs commands in its execution environment.

**Note:** `free -h` is available on Linux environments but may not be available on every agent or container image.

---

# Part 11 – Knowledge Check

## 23. Module 1 Assessment

Answer the following questions to verify your understanding.

### Q1. What is Jenkins primarily used for?

A. Database management

B. Automation of software development workflows

C. Network monitoring

D. Operating system installation

### Q2. What is the default Jenkins web port?

A. 3000

B. 5000

C. 8080

D. 9090

### Q3. What is the primary responsibility of the Jenkins Controller?

A. Only run Docker containers

B. Manage Jenkins and schedule builds

C. Host GitHub repositories

D. Compile every application

### Q4. Why do we use a Docker volume for Jenkins?

A. To increase CPU

B. To expose Jenkins UI

C. To persist Jenkins data

D. To install Git

### Q5. What is a Jenkins Agent?

A. A Git repository

B. A machine or environment that executes assigned builds

C. A Jenkins plugin

D. A Docker image registry

### Q6. What does BUILD_NUMBER represent?

A. Docker image version

B. Current Jenkins build number

C. Jenkins port

D. Git branch name

### Q7. What is a Freestyle Job?

A. A basic UI-configured Jenkins job

B. A Docker container

C. A GitHub branch

D. A Kubernetes cluster

### Q8. Which command displays Jenkins container logs?

A. `docker images`

B. `docker logs jenkins`

C. `docker volume ls`

D. `docker network ls`

<details>
<summary><strong>Click here to view quiz answers</strong></summary>

| Question | Answer |
|---|---|
| Q1 | B |
| Q2 | C |
| Q3 | B |
| Q4 | C |
| Q5 | B |
| Q6 | B |
| Q7 | A |
| Q8 | B |

</details>

---

# Part 12 – Homework & Assignment

## 24. Assignment 1: Jenkins Installation

Install Jenkins using Docker and submit the following:

1. Docker version output.
2. Jenkins container running status.
3. Jenkins dashboard screenshot.
4. Initial plugin installation screenshot.
5. Jenkins administrator dashboard screenshot.

## 25. Assignment 2: Freestyle Job Automation

Create a Jenkins Freestyle Job named:

`Python-Environment-Check`

The job should:

1. Display Python version.
2. Display pip version.
3. Display current date and time.
4. Display the current user.
5. Display Jenkins build number.
6. Display workspace location.
7. Display the hostname.

Expected commands:

```bash
python3 --version
pip3 --version
date
whoami
echo $BUILD_NUMBER
echo $WORKSPACE
hostname
```

Learners should submit their job configuration and Console Output.

**Note:** The commands should be executed on an environment that has Python and pip installed.

---

# Part 13 – Module Summary

## 26. What Did We Learn?

| Topic | Expected Knowledge |
|---|---|
| Jenkins | Purpose and use cases |
| CI/CD | CI, Continuous Delivery and Deployment |
| Architecture | Controller and Agent |
| Jobs | Jobs, builds and workspaces |
| Docker | Installing Jenkins using Docker |
| Configuration | Initial setup and plugins |
| Dashboard | Jenkins UI navigation |
| Freestyle | Creating and executing jobs |
| Troubleshooting | Basic Docker and Jenkins commands |

---


# Module 1 Final Deliverable

By the end of this module, every learner should have:

1. A working Jenkins instance running in Docker.
2. Jenkins configured with an administrator account.
3. Basic understanding of Jenkins architecture.
4. At least one successfully executed Freestyle Job.
5. Knowledge of Jenkins environment variables.
6. Completed hands-on exercises and assignments.

**Congratulations! You have successfully completed Module 1 – Jenkins Fundamentals & Setup.**

