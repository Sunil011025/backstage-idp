# 🚀 Internal Developer Platform (IDP) using Backstage on Kubernetes

## 📌 Overview

This project is a **Cloud-Native Internal Developer Platform (IDP)** built using Backstage and Kubernetes.
It enables developers to **self-service infrastructure and automate workflows** without depending on DevOps teams.

---

## 🎯 Objective

* Reduce dependency on DevOps teams
* Automate infrastructure provisioning
* Provide a centralized developer portal
* Improve development speed and productivity

---

## 🧠 Problem Statement

In traditional workflows:

* Developers raise tickets for resources
* Delays occur in repo and infrastructure creation
* No centralized visibility

👉 This project solves it by introducing a **self-service platform**

---

## 🛠️ Tech Stack

* Backstage (React + TypeScript)
* Kubernetes (Minikube / Kubeadm)
* Docker
* AWS (ECR, S3, EC2)
* Terraform
* GitHub

---

## ⚙️ Architecture

```text
Developer → Backstage UI → Backend APIs
                        ↓
      GitHub | AWS | Terraform | Kubernetes
                        ↓
            Automated Resource Creation
```

---

## 🔑 Key Features

* 📂 Software Catalog (centralized services)
* 🚀 One-click GitHub repository creation
* ☁️ Automated S3 bucket provisioning (Terraform)
* 📊 Kubernetes monitoring (pods, logs)
* 🔌 Plugin-based architecture

---

## 🔄 Workflow

1. Developer logs into Backstage
2. Selects action (create repo / provision infra)
3. Backstage triggers APIs
4. GitHub / AWS / Kubernetes execute tasks
5. Resources are created automatically

---

## 📦 Kubernetes Workflow

* Docker image built for Backstage
* Image pushed to AWS ECR
* Kubernetes Deployment created
* Pods run the application
* Service exposes app via NodePort
* Kubernetes ensures auto-restart (self-healing)

---

## 🧪 Results

* ✅ Backstage UI deployed successfully
* ✅ GitHub repositories created automatically
* ✅ S3 buckets provisioned via Terraform
* ✅ Kubernetes services monitored
* ✅ Reduced manual effort and time

---

## 🚧 Challenges Faced

* Kubernetes resource limitations
* Configuration of GitHub & AWS integrations
* Handling pod crashes (502 Bad Gateway issue)

---

## 🔮 Future Scope

* Add RBAC (Role-Based Access Control)
* Integrate CI/CD pipelines
* Add monitoring (Prometheus, Grafana)
* Improve security with secrets management
* Production-grade deployment

---

## 🏆 Achievement

* 🥇 Top Performer – Project Expo
* 📜 Merit Certificate Awarded

---

## 🤝 Contribution

This project was developed as part of a team effort.
My role focused on **Kubernetes deployment, management, and monitoring**.

---

## 📷 Screenshots (Add Here)
<img width="1919" height="978" alt="Screenshot 2026-04-06 214656" src="https://github.com/user-attachments/assets/c0c6b96f-bdda-46f2-ac44-8d0ab5ac86f5" />
<img width="1919" height="982" alt="Screenshot 2026-04-06 214628" src="https://github.com/user-attachments/assets/15cc7b22-188b-4d48-9909-c55df535babd" />

---

## 📄 License

This project is for educational and demonstration purposes.

---

## 🙌 Acknowledgment

Special thanks to mentors and team members for their support.

---
