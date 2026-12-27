# 🐱🐶 Kubernetes Cats vs Dogs Voting Application

## 📌 Project Overview

The **Cats vs Dogs Voting Application** is a containerized microservices-based application deployed on Kubernetes. It allows users to vote for their favorite animal — Cats 🐱 or Dogs 🐶 — and displays the voting results in real time.

The project demonstrates container orchestration, microservices communication, Kubernetes deployments, service discovery, application scaling, and database integration.

## 🚀 Project Architecture

The application consists of the following components:

1. **Vote Application (Python):** Provides the frontend voting interface for Cats and Dogs.
2. **Redis:** Temporarily stores incoming votes.
3. **Worker Application (.NET):** Processes votes from Redis and stores them in PostgreSQL.
4. **PostgreSQL:** Stores voting data persistently.
5. **Result Application (Node.js):** Displays the voting results to users.
6. **Kubernetes:** Manages application deployments, pods, services, and scaling.

## 🏗️ Architecture Workflow

```text
          User
           |
           v
    Vote Application
        (Python)
           |
           v
         Redis
           |
           v
     Worker (.NET)
           |
           v
      PostgreSQL
           |
           v
    Result Application
        (Node.js)
           |
           v
      Voting Results
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 / Ubuntu | Infrastructure |
| Docker | Containerization |
| Kubernetes | Container orchestration |
| Python | Voting application |
| .NET | Worker application |
| Node.js | Result application |
| Redis | Temporary vote storage |
| PostgreSQL | Database |
| kubectl | Kubernetes management |
| YAML | Kubernetes configuration |

## ⚙️ Key Features

- Developed a Cats vs Dogs voting application using microservices architecture.
- Containerized application components using Docker.
- Deployed multiple microservices on Kubernetes.
- Configured Kubernetes Deployments and Services.
- Integrated Redis for temporary vote storage.
- Integrated PostgreSQL for persistent vote storage.
- Scaled the voting application to multiple replicas.
- Implemented rolling updates for application deployment.
- Managed application communication using Kubernetes Services.

## ☸️ Kubernetes Implementation

The following Kubernetes resources are used in the project:

- **Deployments:** Manage application containers and replicas.
- **Pods:** Run individual application components.
- **Services:** Enable communication between microservices.
- **Replica Scaling:** Increase application availability and capacity.
- **Rolling Updates:** Update application versions with minimal downtime.

## 📂 Project Structure

```text
kubernetes-voting-project/
│
├── vote/
│   ├── Dockerfile
│   └── application files
│
├── result/
│   ├── Dockerfile
│   └── application files
│
├── worker/
│   ├── Dockerfile
│   └── application files
│
├── redis/
│
├── postgres/
│
├── kubernetes/
│   ├── vote-deployment.yaml
│   ├── vote-service.yaml
│   ├── redis-deployment.yaml
│   ├── postgres-deployment.yaml
│   ├── worker-deployment.yaml
│   ├── result-deployment.yaml
│   └── result-service.yaml
│
└── README.md
```

*Note: Adjust the folder and YAML filenames to match your actual GitHub repository.*

## 💻 Kubernetes Commands

### Check Kubernetes Nodes
```bash
kubectl get nodes
```

### Check Running Pods
```bash
kubectl get pods
```

### Check Kubernetes Services
```bash
kubectl get services
```

### Check Deployments
```bash
kubectl get deployments
```

### Scale Voting Application
```bash
kubectl scale deployment vote --replicas=5
```

### Verify Replicas
```bash
kubectl get pods
```

### Update Application Image
```bash
kubectl set image deployment/vote vote=<NEW_IMAGE>
```

### Check Rolling Update Status
```bash
kubectl rollout status deployment/vote
```

### Rollback Deployment
```bash
kubectl rollout undo deployment/vote
```

## 📊 Project Learning Outcomes

Through this project, I gained practical experience in:

- Kubernetes cluster and workload management.
- Docker image building and container deployment.
- Microservices architecture and communication.
- Kubernetes Service discovery.
- Horizontal application scaling.
- Rolling updates and deployment rollbacks.
- Redis and PostgreSQL integration.
- Troubleshooting Kubernetes pods and deployments.

## 🎯 Conclusion

This project helped me gain hands-on experience with Kubernetes and container orchestration by deploying a complete microservices-based voting application. It demonstrates how multiple application components communicate, scale, and operate together in a Kubernetes environment.

## 👨‍💻 Author

**Aditya Sheshrao Jadhav**

GitHub: https://github.com/Aditya-8899

Project: Kubernetes Cats vs Dogs Voting Application

---

⭐ If you find this project useful, feel free to explore the repository and give it a star!

![image alg](https://github.com/Aditya-8899/kubernetes-voting-project/blob/d04f94f02c1c627de77446ecd1afd4753f6ae187/image.)
![Result Dashboard](https://github.com/Aditya-8899/kubernetes-voting-project/blob/main/Screenshot%202026-12-27%20214247.png?raw=true)
![image alg](https://github.com/Aditya-8899/kubernetes-voting-project/blob/main/image.png?raw=true)
