<div align="center">

<img src="./docs/assets/header.svg" alt="Som Shanker Pandey, DevOps Engineer and AWS Community Builder" width="100%">

<br>

<a href="mailto:sompandey9876@gmail.com?subject=Hiring%20inquiry%3A%20DevOps%20Engineer"><img src="./docs/assets/hire.svg" alt="Hire me" width="300"></a>

**[Live portfolio](https://Sompandey01.github.io)** &nbsp;|&nbsp; **[LinkedIn](https://www.linkedin.com/in/som-shanker-pandey/)** &nbsp;|&nbsp; **[GitHub](https://github.com/sompandey01)**

<img src="./docs/assets/divider.svg" alt="" width="100%">

</div>

## Choose your route

This page is built to be skimmed. Pick the path that matches why you are here.

| If you are a... | Start here |
|---|---|
| **Recruiter** | [Credentials](#credentials), then the **Hire me** button above |
| **Engineer** | [How my pipelines work](#how-my-pipelines-work), then the [project case files](#project-case-files) |
| **Hiring manager** | The [multi-region case study](#project-case-files), which shows how I design for failure |

## Who I am

<div align="center">
<img src="./docs/assets/terminal.svg" alt="Terminal card: som-shanker-pandey, DevOps Engineer and AWS Community Builder, SAA-C03 and KCNA, AWS Terraform Kubernetes GitHub Actions Argo CD Prometheus, open to relocate" width="100%">
</div>

<br>

I build the pipelines and infrastructure that move code from a commit to production safely. My work centres on **AWS, Terraform, Kubernetes, GitOps and DevSecOps**: infrastructure written as code, security scanning inside the pipeline, and monitoring from day one.

I am an **AWS Community Builder** (Networking and Content Delivery) and studied Computer Applications at Chhatrapati Shahu Ji Maharaj University, Kanpur (2022 to 2025).

## By the numbers

<div align="center">
<img src="./docs/assets/stats.svg" alt="4 projects shipped, 99.99% availability, 90% less setup time, 90% smaller Docker images" width="100%">
</div>

## How my pipelines work

Watch a commit travel through the pipeline. Each stage lights up as it passes.

<div align="center">
<img src="./docs/assets/pipeline.svg" alt="Commit, secret scan, code analysis, image scan, registry, GitOps sync, EKS cluster" width="100%">
</div>

<br>

A commit triggers GitHub Actions. Gitleaks checks for leaked secrets, SonarQube analyses the code, and Trivy scans the container image. Images that pass go to Amazon ECR, Argo CD syncs the cluster from Git (and rolls back if a health check fails), and the workloads run on AWS EKS with Prometheus and Grafana watching.

## Project case files

Click a case file to open it.

<details>
<summary><b>Case 01: Multi-Region 3-Tier AWS Infrastructure</b> &nbsp;|&nbsp; Terraform, Aurora Global Database, Packer, Lambda</summary>
<br>

A two-region, three-tier AWS environment defined entirely in Terraform, with cross-region failover. The diagram replays what happens when the primary region goes down.

<div align="center">
<img src="./docs/assets/multi-region.svg" alt="Animated multi-region failover diagram" width="100%">
</div>

- **99.99% availability** using Aurora Global Database and cross-region failover
- **90% less setup time** by building AMIs with Packer and provisioning EC2 through GitHub Actions
- **30-day IAM access key rotation** with a Python (Boto3) Lambda scheduled by CloudWatch, which removes manual credential handling
- **Drift detection** with CloudTrail, Lambda and SNS that sends real-time alerts on unauthorized configuration changes

[View repository](https://github.com/Sompandey01/Multi-Region-3-Tier-AWS)

</details>

<details>
<summary><b>Case 02: ZIDD 2.0</b> &nbsp;|&nbsp; DevSecOps platform on AWS EKS</summary>
<br>

A Spring Boot microservices chat app with a React frontend, run the way a production team would run it.

- **3-service platform on EKS** with a Helm chart, CPU autoscaling from 2 to 5 pods at 70% CPU, and health probes for self-healing
- **Docker images cut by about 90%** (2 GB to 200 MB) using multi-stage builds, lightweight base images and `.dockerignore`
- **GitHub Actions pipeline** with Gitleaks, SonarQube and Trivy, publishing images to Amazon ECR
- **No static AWS keys**: GitHub OIDC for access and AWS Secrets Manager for secrets

[View repository](https://github.com/Sompandey01/ZIDD2.0-DevOps-Platform)

</details>

<details>
<summary><b>Case 03: E-Commerce Microservices Platform</b> &nbsp;|&nbsp; GitOps on AWS EKS</summary>
<br>

Containerized e-commerce microservices on EKS, delivered through a GitOps pipeline that checks code and images before anything deploys.

```mermaid
flowchart LR
    A[Commit] --> B[GitHub Actions]
    B --> C{SonarQube and Trivy pass?}
    C -- no --> X[Pipeline stops]
    C -- yes --> D[Argo CD syncs from Git]
    D --> E[Amazon EKS]
    E --> F[Prometheus and Grafana]
```

- **GitHub Actions and Argo CD** pipeline with SonarQube and Trivy scanning code and images before deployment
- **Scalable microservices** on Amazon EKS with image scanning, resource limits, Route 53 DNS and an ALB
- **Observability** with Prometheus and Grafana, including custom dashboards for cluster health and performance

[View repository](https://github.com/Sompandey01/E-Commerce-Microservices-EKS)

</details>

<details>
<summary><b>Case 04: AI Banking Application</b> &nbsp;|&nbsp; Terraform and GitOps on AWS EKS</summary>
<br>

An AI-powered banking app deployed and monitored on AWS EKS, provisioned with Terraform and delivered through ArgoCD.

- **Terraform-provisioned cluster** built for auto-scaling and high availability
- **GitHub Actions and ArgoCD** delivery with automatic rollback when a health check fails
- **Prometheus and Grafana** for real-time metrics and alerts, reaching 99.99% uptime
- **80% faster time-to-market** than a manual baseline and **90% fewer incidents** through automated health checks and self-healing (measured against a simulated baseline)

[View repository](https://github.com/Sompandey01/AI-BankApp-DevOps)

</details>

## Toolbox

<div align="center">
<img src="./docs/assets/toolbox.svg" alt="Toolbox: AWS, Docker, Kubernetes, Helm, Terraform, Packer, Ansible, GitHub Actions, Argo CD, Jenkins, Gitleaks, Trivy, SonarQube, Prometheus, Grafana, CloudWatch" width="100%">
</div>

<details>
<summary>Same list as text</summary>
<br>

| Layer | Tools |
|---|---|
| **Cloud** | EC2, VPC, S3, IAM, RDS and Aurora, Route 53, ALB, ASG, Lambda, SNS, EKS |
| **Containers** | Docker, Kubernetes, Helm, Docker networking, container security |
| **Infrastructure as code** | Terraform, Packer, Ansible, Python and Boto3, Bash |
| **CI/CD and GitOps** | GitHub Actions, Argo CD, Jenkins, Git and GitHub |
| **DevSecOps** | Gitleaks, Trivy, SonarQube, Checkov, AWS WAF, HashiCorp Vault, Secrets Manager, OWASP practices |
| **Observability** | Prometheus, Grafana, CloudWatch, CloudTrail |

</details>

## Credentials

<div align="center">
<img src="./docs/assets/certs.svg" alt="AWS Certified Solutions Architect Associate SAA-C03, Kubernetes and Cloud Native Associate KCNA, AWS Community Builder" width="100%">
</div>

<br>

Verify: [SAA-C03](https://www.credly.com/badges/9fb1f028-48dc-4f11-b450-908d5124a783/public_url) &nbsp;|&nbsp; [KCNA](https://www.credly.com/badges/5721aae0-8852-41d2-aab4-6ed9f7f09e29/public_url)

## Let's connect

I am open to DevOps and cloud roles and happy to relocate. If you have a role, a question about any of the projects above, or just want to talk pipelines, send a message.

<div align="center">

<a href="mailto:sompandey9876@gmail.com?subject=Hiring%20inquiry%3A%20DevOps%20Engineer"><img src="./assets/hire.svg" alt="Hire me" width="300"></a>

[sompandey9876@gmail.com](mailto:sompandey9876@gmail.com) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/som-shanker-pandey/) &nbsp;|&nbsp; [Portfolio](https://Sompandey01.github.io)

<br>

<img src="./docs/assets/footer.svg" alt="Thanks for scrolling. Let's build something reliable." width="100%">

<sub>Every animation on this page is hand-written SVG. No GIFs and no third-party widgets.</sub>

</div>
