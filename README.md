# Production 3-Tier Architecture on AWS EKS (`ap-southeast-2`)

End-to-end deployment of a multi-tier media platform (`www.media.example.com`) on **Amazon EKS** in the Sydney (`ap-southeast-2`) region, featuring strict network/security group isolation, dual Application Load Balancers, shared EFS storage, managed data services, and keyless **GitHub Actions OIDC CI/CD**.

## Architecture Highlights

- **Multi-AZ VPC (`prod-arch-vpc`):** Segregated Public (`public-az1`, `public-az2`), Web (`web-az1`, `web-az2`), App (`app-az1`, `app-az2`), and Data subnets across `ap-southeast-2a` and `ap-southeast-2c` with NAT Gateway egress (`prod-nat-gw`).
- **Tiered EKS Compute (`prod-media-cluster`):** Dedicated worker node groups labeled `tier=web` (`web-tier-nodes`) and `tier=app` (`app-tier-nodes`) enforced via Kubernetes `nodeSelector` and isolated via `app-tier-sg`.
- **Dual ALB Traffic Flow:**
  - **External ALB (Internet-Facing):** Routes public HTTP traffic in `public-az1`/`public-az2` to the Nginx Web Tier (`tier=web`).
  - **Internal ALB:** Proxies `/api/` requests privately across `app-az1`/`app-az2` to the backend App Tier (`tier=app`).
- **Data & Persistent Storage Layer:**
  - **Amazon EFS (`fs-0101cf815910f6eee`):** Dynamically provisioned `ReadWriteMany` (`RWX`) PersistentVolumeClaim (`efs-media-pvc`) via the Amazon EFS CSI Driver.
  - **Amazon RDS MySQL (`prod-mysql-db`):** Relational backend database injected via Kubernetes `ConfigMap` and `Secret`.
  - **Amazon ElastiCache Valkey Serverless:** Low-latency caching layer.
  - **Amazon S3 (`media-app-static-2026`):** Object storage for static media assets.
- **Zero-Secret CI/CD (`GitHub Actions OIDC`):** Uses short-lived AWS STS tokens via `GitHubActionsEKSDeployRole` mapped into EKS RBAC (`system:masters`) to roll out Kubernetes manifest updates on every push to `main`.

## Repository Structure

```text
├── .github/workflows/
│   └── deploy-eks.yml      # Keyless OIDC CI/CD workflow for Amazon EKS
├── k8s/
│   ├── efs-pvc.yaml        # ReadWriteMany EFS PersistentVolumeClaim
│   ├── app-tier.yaml       # Backend Deployment (tier=app), Service & Internal ALB Ingress
│   └── web-tier.yaml       # Nginx Frontend Deployment (tier=web), ConfigMap & External ALB Ingress
├── .gitignore
└── README.md


