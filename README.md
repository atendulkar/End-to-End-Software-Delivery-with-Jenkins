# Repository: End-to-End-Software-Delivery-with-Jenkins

```text
End-to-End-Software-Delivery-with-Jenkins/
│
├── README.md
│
├── Module-01-Jenkins-Fundamentals/
│   ├── README.md
│   ├── docker-compose.yml
│   ├── commands.md
│   └── screenshots/
│
├── Module-02-Freestyle-Jobs/
│   ├── README.md
│   └── scripts/
│
├── Module-03-Docker-Integration/
│   ├── README.md
│   └── examples/
│
├── Module-04-Project-1-Flask-DooD/
│   ├── README.md
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── Module-05-Jenkins-Pipelines/
│   ├── README.md
│   └── Jenkinsfile
│
├── Module-06-Project-2-Pipeline/
│   ├── README.md
│   └── Jenkinsfile
│
├── Module-07-Multibranch-Pipelines/
│   ├── README.md
│   └── Jenkinsfile
│
└── Module-08-Production-Jenkins/
    └── README.md

```

## Directory Description

| Directory | Description |
|---|---|
| `Module-01-Jenkins-Fundamentals` | Jenkins introduction, installation and basic configuration |
| `Module-02-Freestyle-Jobs` | Freestyle jobs, parameters and build triggers |
| `Module-03-Docker-Integration` | Docker commands and Jenkins Docker integration |
| `Module-04-Project-1-Flask-DooD` | Flask application CI/CD using Jenkins and Docker |
| `Module-05-Jenkins-Pipelines` | Declarative and Scripted Pipelines |
| `Module-06-Project-2-Pipeline` | Freestyle to Pipeline migration project |
| `Module-07-Multibranch-Pipelines` | GitHub integration, PR validation and Multibranch Pipelines |
| `Module-08-Production-Jenkins` | Agents, credentials, security and production practices |

## Repository Guidelines

1. Keep each module's theory and practical instructions in its own `README.md`.
2. Store reusable shell scripts in the relevant module's `scripts/` directory.
3. Store Jenkins pipeline definitions in files named `Jenkinsfile`.
4. Keep Docker configurations such as `Dockerfile` and `docker-compose.yml` alongside the relevant project.
5. Add screenshots wherever they help explain Jenkins UI configurations.
6. Include hands-on exercises and assignments in each module.
7. Avoid committing passwords, API keys, access tokens or other secrets to GitHub.

## Getting Started

Clone the course repository:

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
```

Navigate to the repository:

```bash
cd End-to-End-Software-Delivery-with-Jenkins
```

Start with Module 1:

```bash
cd Module-01-Jenkins-Fundamentals
```

Follow the instructions in the module's `README.md` file.

**Happy Learning!**
