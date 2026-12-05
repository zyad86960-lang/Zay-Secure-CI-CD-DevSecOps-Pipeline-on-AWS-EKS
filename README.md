# zay-devsecops-demo: DevSecOps CI/CD Pipeline on AWS (Jenkins, SonarQube, Trivy, ECR, EKS)

A Jenkins declarative pipeline that gates every change through security scans and quality checks, then ships a container image to Amazon ECR and deploys it to a multi-AZ Amazon EKS cluster, with automatic rollback if the rollout fails.

![Full pipeline success](docs/images/08-full-pipeline-success.png)

## Pipeline Stages

| # | Stage | Tool | What it does |
|---|-------|------|--------------|
| 1 | Git Checkout | Jenkins + GitHub PAT | Pulls the private repo |
| 2 | Trivy FS Scan | Trivy | SCA on the source tree: dependency CVEs, secrets, misconfigs. Fails on HIGH/CRITICAL |
| 3 | Build & Sonar | Maven, JaCoCo, SonarQube | Compiles, runs unit tests, collects coverage, runs SAST, waits on the Quality Gate |
| 4 | ECR Login | AWS CLI + IAM role | Authenticates the agent to ECR with no static keys |
| 5 | Build Image | Docker | Builds the `linux/amd64` image, tagged with `BUILD_NUMBER` |
| 6 | Trivy Image Scan | Trivy | Scans the built image (OS packages, base layers). Fails on HIGH/CRITICAL |
| 7 | Push to ECR | Docker + ECR | Pushes the scanned image to an immutable-tag repository |
| 8 | Update Manifest | `sed` | Pins `deploy-svc.yaml` to the exact image built in this run |
| 9 | Deploy to EKS | kubectl | Applies manifests, waits for rollout, runs `rollout undo` on failure |

Any failed gate stops the pipeline, so an image that did not pass every check never reaches the cluster.

## Pipeline Overview

![Pipeline diagram](docs/images/pipeline-diagram.png)

*Diagram from the CloudWithVarJosh lecture this project follows.*

## Architecture

```
GitHub ──► Jenkins Controller ──SSH──► Jenkins Agent (Docker, Maven, Trivy, AWS CLI, kubectl)
                                          │
                     ┌────────────────────┼─────────────────────┐
                     ▼                    ▼                     ▼
                SonarQube            Amazon ECR           Amazon EKS (2 AZs)
             (PostgreSQL, EC2)    (immutable tags)     (Deployment + NodePort Svc)
```

| Component | Details |
|-----------|---------|
| Jenkins controller | EC2, Ubuntu 24.04, Java 21, schedules jobs only |
| Jenkins agent | EC2, SSH-launched, label `docker-maven-trivy`, runs all builds |
| SonarQube | EC2, Ubuntu 22.04, PostgreSQL, systemd service |
| Registry | Amazon ECR, immutable tags (`latest` excluded) |
| Cluster | Amazon EKS 1.32 via `eksctl`, managed node group across 2 AZs |

## Results

### Trivy FS scan passes on clean code

![Trivy FS scan passes on clean code](docs/images/01-trivy-fs-pass.png)

### Trivy FS scan blocks a vulnerable dependency and a secret

![Trivy FS scan blocks a vulnerable dependency and a secret](docs/images/02-trivy-fs-fail.png)

### Maven build + SonarQube analysis

![Maven build + SonarQube analysis](docs/images/03-build-and-sonar.png)

### Docker image build (`linux/amd64`)

![Docker image build (`linux/amd64`)](docs/images/04-image-build.png)

### Trivy image scan

![Trivy image scan](docs/images/05-trivy-image-scan.png)

### Push to ECR

![Push to ECR](docs/images/06-push-to-ecr.png)

### Manifest updated with the new image tag

![Manifest updated with the new image tag](docs/images/07-update-deployment.png)

### Full pipeline: deploy to EKS + post actions

![Full pipeline: deploy to EKS + post actions](docs/images/08-full-pipeline-success.png)

## Security Design

- **Shift-left scanning:** SAST (SonarQube), SCA (Trivy FS), and image scanning (Trivy image) at separate stages.
- **Quality Gate enforcement:** `-Dsonar.qualitygate.wait=true` fails the build when coverage or rules are violated.
- **No static AWS keys:** the agent uses an EC2 IAM role (`AmazonEC2ContainerRegistryPowerUser` + inline `eks:DescribeCluster`).
- **Least-privilege cluster access:** the role is mapped in `aws-auth` to `system:authenticated` only, then granted a narrow `ClusterRole` (deployments, replicasets, pods, services, namespaces).
- **Secrets handling:** tokens live in Jenkins credentials and are injected with `withCredentials` so they are masked in logs.
- **Immutable, traceable images:** each build is tagged with `BUILD_NUMBER`.
- **Resilient deploys:** `topologySpreadConstraints` spread pods across AZs; failed rollouts are rolled back automatically.

## Repository Structure

```
.
├── Jenkinsfile              # Full pipeline definition
├── Dockerfile               # eclipse-temurin:21 runtime image
├── deploy-svc.yaml          # Deployment (2 replicas) + NodePort Service
├── clusterrole-binding.yaml # RBAC for the Jenkins agent
├── eks-config.yaml          # eksctl cluster config
├── pom.xml
├── src/
└── docs/images/             # Screenshots
```

## Prerequisites

- AWS account with permissions for EC2, IAM, ECR, EKS
- Three EC2 instances: Jenkins controller, Jenkins agent, SonarQube (`c7i-flex.large` or similar)
- Private GitHub repo and a PAT with `repo` scope
- `aws` CLI and `eksctl` on your admin machine

## Setup

### 1. Jenkins controller + agent

```bash
# Controller and agent: Java 21
sudo apt update && sudo apt install -y openjdk-21-jdk

# Agent: dedicated user
sudo useradd -m -s /bin/bash jenkins

# Controller (as jenkins): SSH key for the agent
ssh-keygen -t ed25519 -f /var/lib/jenkins/.ssh/jenkins-agent-key -C "jenkins-agent-access"
```

Add the public key to `/home/jenkins/.ssh/authorized_keys` on the agent, then in Jenkins: **Manage Jenkins → Nodes → New Node** with label `docker-maven-trivy`, launch method SSH, host key strategy *Known hosts file*.

### 2. Agent tooling

```bash
# Trivy
wget https://github.com/aquasecurity/trivy/releases/download/v0.67.2/trivy_0.67.2_Linux-64bit.deb
sudo dpkg -i trivy_0.67.2_Linux-64bit.deb

# AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip && sudo ./aws/install

# Docker (follow the official Ubuntu repo steps), then:
sudo usermod -aG docker jenkins

# kubectl (match the EKS version)
curl -LO https://dl.k8s.io/release/v1.32.0/bin/linux/amd64/kubectl
chmod +x kubectl && sudo mv kubectl /usr/local/bin/
```

### 3. SonarQube

```bash
sudo apt install -y openjdk-21-jre postgresql postgresql-contrib
sudo -u postgres psql -c "CREATE ROLE sonar WITH LOGIN ENCRYPTED PASSWORD '<password>';"
sudo -u postgres psql -c "CREATE DATABASE sonarqube OWNER sonar;"

cat <<'EOT' | sudo tee /etc/sysctl.d/99-sonarqube.conf
vm.max_map_count=524288
fs.file-max=131072
EOT
sudo sysctl --system
```

Install SonarQube under `/opt/sonarqube-current`, set the `sonar.jdbc.*` properties, and run it as a `systemd` service under the `sonar` user. Then create the project, a Quality Gate (coverage condition), and a token for Jenkins.

### 4. Jenkins configuration

| Item | Type | ID |
|------|------|----|
| GitHub PAT | Username with password | `github-pat` |
| SonarQube token | Secret text | `sonarqube-token` |
| Maven | Global Tool Configuration | `maven3` |

### 5. ECR repository and IAM

```bash
aws ecr create-repository \
  --repository-name zay-devsecops-demo \
  --image-tag-mutability IMMUTABLE_WITH_EXCLUSION \
  --image-tag-mutability-exclusion-filters filterType=WILDCARD,filter=latest \
  --region us-east-1
```

> If your AWS CLI version does not support tag-mutability exclusions, create the repo in the console instead.

Attach an IAM role to the agent with `AmazonEC2ContainerRegistryPowerUser` and an inline policy allowing `eks:DescribeCluster` on your cluster.

### 6. EKS cluster and RBAC

```bash
eksctl create cluster -f eks-config.yaml
kubectl get nodes --show-labels | grep topology.kubernetes.io/zone

# Map the Jenkins role (system:authenticated only)
kubectl -n kube-system edit configmap aws-auth

# Narrow RBAC for the pipeline
kubectl apply -f clusterrole-binding.yaml
```

### 7. Create the pipeline job

**New Item → Pipeline → Pipeline script from SCM** → Git, credentials `github-pat`, branch `*/main`, script path `Jenkinsfile`. Click **Build Now**.

## Jenkinsfile (condensed)

```groovy
pipeline {
  agent { label 'docker-maven-trivy' }
  tools { maven 'maven3' }
  environment {
    SONAR_IP     = '<sonarqube-private-ip>'
    ECR_REGISTRY = '<account-id>.dkr.ecr.us-east-1.amazonaws.com'
    IMAGE_REPO   = "${ECR_REGISTRY}/zay-devsecops-demo"
  }
  stages {
    stage('Trivy FS Scan') {
      steps { sh 'trivy fs --exit-code 1 --severity HIGH,CRITICAL .' }
    }
    stage('build & sonar') {
      steps {
        withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
          sh '''mvn clean verify sonar:sonar \
            -Dsonar.projectKey=devsecops-demo \
            -Dsonar.host.url="http://${SONAR_IP}:9000" \
            -Dsonar.token="${SONAR_TOKEN}" \
            -Dsonar.qualitygate.wait=true'''
        }
      }
    }
    stage('Ecr-login') {
      steps { sh 'aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin $ECR_REGISTRY' }
    }
    stage('image build') {
      steps { sh 'docker build --platform linux/amd64 -t "$IMAGE_REPO:$BUILD_NUMBER" -t "$IMAGE_REPO:latest" .' }
    }
    stage('trivy image scan') {
      steps { sh '''mkdir -p "$HOME/trivy-tmp" "$HOME/.cache/trivy"
        export TMPDIR="$HOME/trivy-tmp"
        trivy image --cache-dir "$HOME/.cache/trivy" --scanners vuln --exit-code 1 --severity HIGH,CRITICAL "$IMAGE_REPO:$BUILD_NUMBER"''' }
    }
    stage('Push to ECR') {
      steps {
        sh 'docker push "$IMAGE_REPO:$BUILD_NUMBER"'
        sh 'docker push "$IMAGE_REPO:latest"'
      }
    }
    stage('Update Deployment') {
      steps { sh 'sed -i "s|image:.*|image: $IMAGE_REPO:$BUILD_NUMBER|g" deploy-svc.yaml' }
    }
    stage('Deploy to Kubernetes') {
      steps {
        sh '''#!/bin/bash -l
aws eks update-kubeconfig --region us-east-1 --name zay-devsecops-eks --kubeconfig /home/jenkins/.kube/config
kubectl create ns zay-devsecops --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f deploy-svc.yaml
kubectl rollout status -n zay-devsecops deployment/zay-devsecops-demo --timeout=60s || {
  kubectl rollout undo -n zay-devsecops deployment/zay-devsecops-demo || true
  exit 1
}'''
      }
    }
  }
  post {
    success { echo "Build ${env.BUILD_NUMBER} succeeded" }
    failure { echo "Build ${env.BUILD_NUMBER} failed" }
    always  { echo "Build ${env.BUILD_NUMBER} finished" }
  }
}
```

## Verification

```bash
kubectl get ns
kubectl get deploy -n zay-devsecops
kubectl get pods -n zay-devsecops -o wide     # pods spread across AZs
kubectl rollout status -n zay-devsecops deployment/zay-devsecops-demo
```

## Testing the Gates

**Trivy FS scan**: the first run was clean and the stage passed. I then added a known-vulnerable dependency to `pom.xml` and a `secrets.txt` file containing a fake AWS access key:

```xml
<dependency>
  <groupId>org.apache.logging.log4j</groupId>
  <artifactId>log4j-core</artifactId>
  <version>2.14.0</version>
</dependency>
```

The pipeline failed at the gate, as intended:

| Target | Type | Vulnerabilities | Secrets |
|--------|------|-----------------|---------|
| `pom.xml` | pom | 3 | - |
| `secrets.txt` | text | - | 1 |

After removing both, the pipeline went green again.

**Trivy image scan**: scans the built image `zay-devsecops-demo:<BUILD_NUMBER>` and reports findings across the Ubuntu base layer, `app/app.jar`, and `usr/bin/pebble` (Go binary).

| Other gates | How to trigger |
|-------------|----------------|
| Quality Gate | Set the coverage condition above what the unit tests reach |
| Rollout rollback | Deploy an image tag that does not exist in ECR |

## Challenges and Lessons

- Trivy needed a dedicated cache directory and temp dir (`--cache-dir`, `TMPDIR`) on the agent, and `--scanners vuln` to keep image scans fast
- <add the fix you applied to get the image scan to pass>
- <add any Docker group, IAM, or aws-auth issue you hit>
- Took about 35 builds to get the full pipeline green, iterating with Jenkins Replay

## Possible Improvements

- Ingress / AWS Load Balancer Controller with TLS instead of NodePort
- Multibranch pipeline with GitHub webhook triggers
- GitOps with Argo CD
- Deploy by image digest instead of tag
- Image signing (Cosign) and admission policies (Kyverno / Gatekeeper)
- Secrets from AWS Secrets Manager or Vault
- Helm or Kustomize for manifests
- Progressive delivery with Argo Rollouts

## Cleanup

```bash
eksctl delete cluster -f eks-config.yaml
```

Also terminate the three EC2 instances and delete the ECR repository to avoid charges.

## Acknowledgements

Built following the *Complete DevSecOps CI/CD Pipeline* lecture by [CloudWithVarJosh](https://www.youtube.com/watch?v=9LXZm0Fryfw). The pipeline diagram is from that lecture. Everything else was implemented and run in my own AWS account (`us-east-1`).

## Author

**Zyad**, Electronics and Communication Engineering student, building a DevOps and cloud portfolio.
GitHub: [zyad86960-lang](https://github.com/zyad86960-lang)
