<p align="center">
  <img src="./assets/banner.svg" alt="Md. Aulad Hossen — DevOps & Cloud Engineer" width="100%" />
</p>

# Hi, I'm Md. Aulad Hossen 👋

### DevOps & Cloud Engineer · AWS · Terraform · Kubernetes · Argo CD · CI/CD

[![LinkedIn](https://img.shields.io/badge/LinkedIn-auladwd-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/auladwd)
[![Portfolio](https://img.shields.io/badge/Portfolio-auladhossen.com-0284C7?style=flat&logo=googlechrome&logoColor=white)](https://auladhossen.com)
[![Email](https://img.shields.io/badge/Email-auladinfo%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:auladinfo@gmail.com)
![Location](https://img.shields.io/badge/Dhaka%2C%20Bangladesh-Open%20to%20Global%20Remote-10B981?style=flat)

---

## 🧭 About Me

- **13+ years of enterprise IT** on Bangladesh's national identity and electoral-roll programs under the **Election Commission Secretariat** (IDEA Project Phase 1 & 2, PERP & FINIDC).
- **Assistant Programmer since 2021**: I build internal web applications (Task Management, HRM) with **Next.js and the MERN stack**.
- **Hands-on DevOps engineering**: I built cloud, container, CI/CD, GitOps and observability projects in structured training (bongodev / Ostad) and keep practising in independent labs. Every project is public below.
- I'm looking for a **DevOps / Cloud Engineering role** where I can combine software development experience with infrastructure automation.

---

## 🛠️ Tech Stack

| Domain | Tools |
| :--- | :--- |
| **Cloud & IaC** | AWS (EC2, VPC, public/private subnets, NAT Gateway, RDS, S3, IAM, Security Groups) · Terraform modules · LocalStack |
| **Containers & Orchestration** | Docker · Docker Compose · Kubernetes (kubeadm, kind, Minikube) · Helm · Nginx reverse proxy |
| **CI/CD & GitOps** | GitHub Actions · Jenkins · Argo CD · Docker Hub · commit-SHA image tagging · Trivy image scanning |
| **Observability** | Prometheus · Grafana · Loki · Promtail · Alertmanager · Node Exporter |
| **Linux & Security** | Linux administration · Oracle Linux · SSH hardening · UFW · IAM roles (least privilege) · Bash |
| **Software Development** | JavaScript · TypeScript · Node.js · Express.js · React · Next.js · Socket.IO · REST APIs · JWT · Firebase Auth |
| **Data** | MongoDB · PostgreSQL · Redis · Amazon RDS · Oracle Data Integrator 11g (training) |

<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
</p>

---

## 🚀 Featured DevOps Projects

| Project | What I built | Stack |
| :--- | :--- | :--- |
| **[GitOps Delivery Pipeline](https://github.com/auladwd/gitops-k8s-argocd-pipeline)** | Dev/Stage/Prod delivery for a React + Express/Socket.IO chat app. GitHub Actions builds images, tags them with the commit SHA, pushes them to Docker Hub and commits the new tag to the GitOps repo; Argo CD syncs each environment. | `Kubernetes` `Argo CD` `GitHub Actions` `Terraform` |
| **[AWS Serverless Platform with Terraform](https://github.com/auladwd/aws-terraform-serverless-platform)** | Cost-optimized AWS cloud platform built with modular Terraform (VPC, IMDSv2 EC2 + SSM, encrypted S3, API Gateway v2, Python 3.12 Lambda, DynamoDB, Budgets) and GitHub Actions CI/CD + Trivy IaC security scanning. | `AWS` `Terraform` `Lambda` `API Gateway` `DynamoDB` `Trivy` |
| **[Ansible Linux Server Automation](https://github.com/auladwd/ansible-linux-server-automation)** | Idempotent Ansible automation that provisions and hardens two Ubuntu 24.04 EC2 servers from a WSL control node — modular common/nginx/docker roles, SSH hardening, UFW + Fail2Ban, health checks and GitHub Actions CI. Proven on real EC2 with screenshot evidence (second run changed=0). | `Ansible` `AWS EC2` `Ubuntu 24.04` `Nginx` `Docker` |
| **[Observability Stack for a 3-Tier App](https://github.com/auladwd/observability-prometheus-grafana-loki)** | A React/Express/PostgreSQL app on EC2 with a separate monitoring server running Prometheus, Grafana, Loki and Alertmanager, with Node, Nginx, PostgreSQL and custom app exporters. | `Prometheus` `Grafana` `Loki` `AWS EC2` |
| **[CI/CD & DevSecOps Pipeline](https://github.com/auladwd/cicd-devsecops-github-actions-trivy)** | GitHub Actions pipeline with ESLint and tests, a multi-stage non-root image, a Trivy scan that fails on HIGH/CRITICAL CVEs, and SHA + semantic version tags pushed to Docker Hub. | `GitHub Actions` `Trivy` `Docker` |
| **[Kubernetes Microservices with Helm](https://github.com/auladwd/kubernetes-helm-microservices)** | API gateway, task service and Redis on Minikube with NGINX Ingress, ConfigMaps/Secrets, probes, rolling updates, HPA, and a Helm chart with prod overrides. | `Kubernetes` `Helm` `HPA` `Ingress` |
| **[Multi-Tier Docker Compose + Nginx](https://github.com/auladwd/docker-compose-nginx-multi-tier)** | Nginx reverse proxy, Node.js API, PostgreSQL and Redis with multi-stage Alpine images, non-root containers, an internal backend network, health checks and rate limiting. | `Docker Compose` `Nginx` `PostgreSQL` `Redis` |

**More labs:** [LocalStack event-driven serverless](https://github.com/auladwd/localstack-serverless-lab) · [AWS EC2, IAM & Linux hardening](https://github.com/auladwd/aws-ec2-iam-linux-hardening) · [Jenkins pipeline demo](https://github.com/auladwd/jenkins-demo-app)

---

## 💼 Experience — Election Commission Secretariat, Bangladesh

**Assistant Programmer** · IDEA Project (2nd Phase) · *Nov 2021 – Present*
- Develop and enhance internal applications that support project operations, including Task Management and Human Resource Management (HRM).
- Built a Task Management application with Next.js, MongoDB, Tailwind CSS, DaisyUI and Firebase Authentication. It has role-based access (Super Admin, Team Leader, Staff), analytics dashboards, PDF/Excel reports, notifications and activity logging.

**Technical Expert** · IDEA Project · *Oct 2018 – Oct 2021*

**Technical Support** · IDEA Project · *Apr 2013 – Oct 2018*

**Technical Expert (Field Level)** · PERP & FINIDC Project · *Jul 2012 – Dec 2012*

---

## 🎓 Training & Education

- **DevOps & Cloud Engineering**: bongodev / Ostad (completed)
- **Complete Web Development with MERN Stack**: Programming Hero (completed)
- **Network Administration (Windows & Linux)** and **Website Design, Development & Outsourcing**: Bangladesh Computer Council (BCC)
- **Oracle Linux System Administration · Oracle Data Integrator 11g · Unix & Linux Essentials**: Tiger IT Bangladesh
- **Diploma in Computer Science & Application**: Bangladesh Open University
- **Master's in Management**: National University

---

## 📊 GitHub Stats

<p align="left">
  <img height="160" src="https://streak-stats.demolab.com/?user=auladwd&theme=github-dark-blue&hide_border=true" alt="GitHub streak" />
</p>

---

## 📫 Contact

[auladhossen.com](https://auladhossen.com) · [LinkedIn](https://linkedin.com/in/auladwd) · [auladinfo@gmail.com](mailto:auladinfo@gmail.com)

*Open to remote DevOps / Cloud Engineering roles and contract work.*
