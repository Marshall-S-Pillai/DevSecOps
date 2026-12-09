# DevSecOps Calculator Application

A sample Java Spring Boot application with a Calculator UI, integrated with a full DevSecOps GitHub Actions pipeline including SonarQube, Trivy, GitLeaks, Docker, and Kubernetes deployment.

## Repository Structure
- Java Spring Boot app with Thymeleaf calculator UI
- Dockerfile
- Kubernetes manifests
- Advanced reusable GitHub Actions workflow

## Local Run
```bash
mvn spring-boot:run
# Open http://localhost:8080
```

## Running the Pipeline on EC2 with Minikube

### Prerequisites on EC2 (Ubuntu)
1. Install Docker, Minikube, kubectl:
```bash
# Docker
sudo apt update && sudo apt install -y docker.io
sudo usermod -aG docker $USER

# Minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

2. Start Minikube:
```bash
minikube start --driver=docker
minikube status
```

3. Enable Ingress (optional):
```bash
minikube addons enable ingress
```

### GitHub Setup
1. Create repository named **DevSecOps**
2. Push this code
3. Set secrets in GitHub repo settings:
   - `SONAR_TOKEN` (from SonarQube/SonarCloud)
   - `SONAR_HOST_URL` (e.g., http://your-sonarqube:9000 or https://sonarcloud.io)
   - For GHCR, GITHUB_TOKEN is used automatically

### Running Pipeline
- Push to main or open PR → pipeline triggers
- For deployment to Minikube on EC2:
  - **Recommended**: Install GitHub Actions self-hosted runner on the EC2 instance
    ```bash
    # On EC2
    mkdir actions-runner && cd actions-runner
    curl -o actions-runner-linux-x64-2.319.1.tar.gz -L https://github.com/actions/runner/releases/download/v2.319.1/actions-runner-linux-x64-2.319.1.tar.gz
    tar xzf ./actions-runner-linux-x64-2.319.1.tar.gz
    ./config.sh --url https://github.com/YOUR_USER/DevSecOps --token YOUR_TOKEN
    ./run.sh
    ```
  - Update the deploy job to use `runs-on: self-hosted`
  - Then `kubectl apply -f k8s/` will deploy to local Minikube

- Access app: `minikube service calculator-service`

### SonarQube
- Self-host SonarQube on another EC2 or use SonarCloud (free for public repos)

## Advanced Features in Pipeline
- Reusable workflow (`reusable-devsecops.yml`)
- Secrets scanning (GitLeaks)
- SAST (SonarQube)
- Container scanning (Trivy FS + Image)
- SARIF upload to GitHub Security tab
- Multi-stage security gates
- Docker multi-arch ready (extendable)

## 2027 AI-Based CI/CD Vision for Automated PRs

By 2027, CI/CD will be heavily AI-augmented:

1. **AI Code Review Agents**: GitHub Copilot Workspace / custom agents (using Claude 4 / GPT-5 / Grok) automatically review PRs, suggest fixes, and even open follow-up PRs.
2. **Auto-PR Generation**: AI agents detect issues from Trivy/Sonar failures, generate fix PRs with dependency updates, vulnerability patches.
3. **Intelligent Pipeline Optimization**: AI predicts flaky tests, optimizes job parallelization, auto-scales runners.
4. **Natural Language to Pipeline**: "Deploy calculator to staging with canary" → AI generates and runs the workflow.
5. **Self-Healing Deployments**: AI monitors K8s metrics (via Prometheus + AI anomaly detection), auto-rolls back or scales.
6. **Policy as Code + AI**: OPA + AI enforcement of security policies before merge.
7. **Tools**: GitHub Actions + Copilot, ArgoCD with AI plugins, Tekton + AI, or custom agents using LangGraph / CrewAI orchestrating tools.

Example future workflow step:
```yaml
- name: AI Auto-Fix Vulnerabilities
  uses: company/ai-security-fixer@v1
  with:
    severity: high
    auto-pr: true
```

This pipeline is designed to be easily extended with such AI steps.
