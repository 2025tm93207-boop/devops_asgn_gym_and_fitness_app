# DevOps Assignment 2: CI/CD Implementation for ACEest Fitness & Gym
**Student ID:** 2025TM93207

## 1. CI/CD Architecture Overview
The implemented pipeline fully automates the integration and deployment of the ACEest Fitness application. The architecture follows a standard industry flow:
1. **Source Control:** Code changes are pushed to GitHub (`feature/assignment-2-cicd` branch).
2. **Continuous Integration (Jenkins):** Jenkins pulls the code, creates a Python virtual environment, and runs static analysis (Flake8). It then executes 133 unit tests using Pytest, enforcing a strict 90% coverage gate.
3. **Code Quality Gate (SonarQube):** Jenkins invokes the SonarQube Scanner. The pipeline will only proceed if the code meets the quality standards (no critical bugs/vulnerabilities).
4. **Containerization (Docker):** A multi-stage Docker image is built, tagged with the Jenkins build number, and pushed to Docker Hub.
5. **Continuous Deployment (Kubernetes):** Jenkins triggers a deployment update on a local Minikube cluster using `kubectl set image`, initiating a zero-downtime Rolling Update.

## 2. Tools & Technologies Used
- **Version Control:** Git & GitHub
- **Build Automation / CI Server:** Jenkins (running via Docker)
- **Testing:** Pytest & Flake8
- **Code Quality:** SonarQube (running via Docker)
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **Orchestration:** Kubernetes (Minikube)

## 3. Challenges Faced & Mitigation Strategies
- **Ephemeral VM Environment:** The lab VM resets and loses session data.
  *Mitigation:* Ensured all Infrastructure-as-Code (Dockerfile, Jenkinsfile, K8s YAMLs) was pushed to GitHub immediately. Utilized Docker volumes (`jenkins_home`) to persist Jenkins data across container restarts.
- **Jenkins Container Isolation:** Jenkins lacked host tools (Python, Docker, Kubectl) and could not reach the Minikube cluster.
  *Mitigation:* Executed `apt-get` inside the running Jenkins container to install required tools. Mounted the host's Docker socket (`/var/run/docker.sock`). Connected the Jenkins container to the Minikube network (`docker network connect minikube jenkins`) and copied the updated `kubeconfig` into the container for K8s authentication.
- **Port Conflicts & Auth Issues:** Port 8080 was occupied, and SonarQube/GitHub rejected initial authentications.
  *Mitigation:* Mapped Jenkins to port `9090`. Generated a SonarQube Global Analysis Token and passed it explicitly using `-Dsonar.login`. Generated a GitHub Personal Access Token (PAT) with `repo` scope to bypass password authentication deprecation.

## 4. Key Automation Outcomes
- **Automated Testing:** 133 Pytest cases successfully passed with 99.70% code coverage.
- **Static Analysis:** SonarQube successfully scanned 21 files, analyzing Python, YAML, and Dockerfile IaC.
- **Container Registry:** Automated Docker Hub pushes with versioning (`:latest` and build-specific tags like `:5`).
- **Deployment:** Fully automated K8s rolling updates. The pipeline verifies the rollout status before marking the build as successful.

## 5. Deployment Strategies Implemented
- **Rolling Update (Implemented):** Configured in the Kubernetes deployment with 2 replicas. When Jenkins pushes a new image tag, Kubernetes replaces the pods one by one, ensuring the application remains available to users with zero downtime.
- **Rollback (Implemented & Verified):** Demonstrated the ability to revert to a previous stable version using `kubectl rollout undo deployment/aceest-app` if a deployment fails or introduces bugs. 
- **Blue-Green / Canary (Conceptual Design):** While not fully automated in this pipeline, the infrastructure supports Blue-Green deployment by utilizing two separate K8s deployments (e.g., `aceest-app-blue` and `aceest-app-green`) and switching the Service selector traffic when a new version is validated.

## 6. Appendix (Links & Screenshots)
- **GitHub Repository:** [https://github.com/2025tm93207-boop/devops_asgn_gym_and_fitness_app](https://github.com/2025tm93207-boop/devops_asgn_gym_and_fitness_app)
- **Docker Hub Repository:** [https://hub.docker.com/r/2025tm93207/aceest-fitness](https://hub.docker.com/r/2025tm93207/aceest-fitness)
- **Screenshots & Evidence:** [Click here to view the `submission_evidences` folder](https://github.com/2025tm93207-boop/devops_asgn_gym_and_fitness_app/tree/feature/assignment-2-cicd/submission_evidences)
  *(Contains screenshots of Jenkins Success, SonarQube Dashboard, Docker Hub, K8s Rollback, and running app)*
