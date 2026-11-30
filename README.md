# AWS EKS WordPress Deployment with Kubernetes and Helm

## Project Overview

This hands-on Cloud Engineering project demonstrates the deployment and management of a containerized WordPress application using Amazon Elastic Kubernetes Service (EKS), Kubernetes, Helm, and AWS Elastic Block Store (EBS).

The project focuses on container orchestration, application deployment, persistent storage, network accessibility, resource management, and cloud security best practices.

## Project Objectives

- Provision a managed Kubernetes environment using Amazon EKS.
- Deploy a containerized WordPress application using Helm.
- Configure persistent storage using AWS EBS gp3 volumes.
- Expose the application through a Kubernetes LoadBalancer service.
- Configure container health checks and resource limits.
- Apply security and least-privilege principles.
- Validate Kubernetes manifests before deployment.

## Technology Stack

| Technology | Purpose |
|---|---|
| Amazon Web Services (AWS) | Cloud infrastructure |
| Amazon EKS | Managed Kubernetes orchestration |
| Amazon EC2 | Kubernetes worker nodes |
| Amazon EBS | Persistent block storage |
| Kubernetes | Container orchestration |
| Helm | Application packaging and deployment |
| Docker | Container technology |
| WordPress | Containerized web application |
| AWS CLI | AWS resource management |
| eksctl | EKS cluster provisioning |
| kubectl | Kubernetes resource management |
| YAML | Infrastructure configuration |
| PowerShell | Command-line administration |
| Git and GitHub | Version control and documentation |

## Architecture

```mermaid
flowchart TD
    A[End User] --> B[AWS Load Balancer]
    B --> C[Kubernetes Service]
    C --> D[WordPress Pod]
    D --> E[Persistent Volume Claim]
    E --> F[Encrypted AWS EBS gp3 Volume]
    D -. Database connection required .-> G[External MySQL or MariaDB]
    H[Amazon EKS Cluster] --- D
    I[Helm Chart] -. Configures .-> C
    I -. Configures .-> D
    I -. Configures .-> E
```

The architecture illustrates the intended updated configuration, including the external database dependency.

## Project Structure

```text
eks-wordpress-project/
├── .gitignore
├── README.md
└── my-microservice/
    ├── .helmignore
    ├── Chart.yaml
    ├── values.yaml
    ├── gp3-storageclass.yaml
    ├── charts/
    └── templates/
        ├── deployment.yaml
        ├── service.yaml
        ├── serviceaccount.yaml
        ├── pvc.yaml
        ├── hpa.yaml
        ├── ingress.yaml
        ├── httproute.yaml
        ├── _helpers.tpl
        ├── NOTES.txt
        └── tests/
            └── test-connection.yaml
```

## Implementation

### 1. Amazon EKS Infrastructure

- Provisioned a managed Kubernetes cluster using eksctl.
- Configured Amazon EC2 worker nodes.
- Verified Kubernetes node readiness using kubectl.
- Worked with essential Kubernetes networking and cluster add-ons.

### 2. Helm Application Deployment

- Created a customizable Helm chart.
- Defined Kubernetes application resources using YAML templates.
- Centralized application settings in values.yaml.
- Configured a version-specific WordPress container image.

### 3. Persistent Storage

- Configured an AWS EBS gp3 StorageClass.
- Defined a 10 GiB Persistent Volume Claim.
- Configured ReadWriteOnce storage access.
- Enabled encryption for newly provisioned EBS volumes.
- Enabled persistent volume expansion.

### 4. Networking

- Configured a Kubernetes LoadBalancer service.
- Configured HTTP application access through port 80.
- Included optional Ingress and Gateway API templates.

### 5. Application Reliability

- Configured Kubernetes liveness probes.
- Configured Kubernetes readiness probes.
- Defined CPU and memory resource requests.
- Defined CPU and memory resource limits.
- Configured a single application replica for the storage architecture.

## Security Improvements

The Helm chart was reviewed and updated to incorporate the following security practices:

- Disabled automatic Kubernetes service account token mounting.
- Enabled encryption at rest for newly provisioned EBS volumes.
- Replaced the latest WordPress image tag with wordpress:6.9-apache.
- Disabled autoscaling for the single-replica storage configuration.
- Created a protective .gitignore file.
- Performed credential pattern scans.
- Reviewed configuration files for sensitive information.

No hardcoded AWS credentials or private SSH keys were identified during the configuration review.

## Application Configuration

| Configuration | Value |
|---|---|
| WordPress Image | wordpress:6.9-apache |
| Helm Chart Version | 0.2.0 |
| Application Replicas | 1 |
| Service Type | LoadBalancer |
| Service Port | 80 |
| Persistent Storage | 10 GiB |
| Storage Type | AWS EBS gp3 |
| Storage Access Mode | ReadWriteOnce |
| Storage Encryption | Enabled for new volumes |
| CPU Request | 300m |
| CPU Limit | 500m |
| Memory Request | 256Mi |
| Memory Limit | 512Mi |
| Horizontal Pod Autoscaling | Disabled |
| Service Account Token Mounting | Disabled |

## Validation and Testing

The updated Helm chart successfully passed the following local validation checks.

### Helm Lint

```powershell
helm lint ./my-microservice
```

Result:

```text
1 chart(s) linted, 0 chart(s) failed
```

### Helm Template Validation

```powershell
helm template my-microservice ./my-microservice
```

Result:

```text
PASS: Helm templates rendered successfully.
```

### Container Image Availability

```powershell
docker manifest inspect wordpress:6.9-apache
```

The WordPress image tag was successfully verified as available.

## Deployment Prerequisites

A functional deployment requires:

- An active Amazon EKS cluster.
- Configured AWS CLI credentials and permissions.
- kubectl configured to communicate with the cluster.
- Helm installed.
- An installed and authorized AWS EBS CSI driver.
- The gp3 StorageClass applied separately.
- A compatible MySQL or MariaDB database.
- Secure database connection configuration.

AWS resources may incur charges when provisioned or running.

## Project Scope and Limitations

This project is a hands-on Cloud Engineering learning environment rather than a production-ready WordPress platform.

The current Helm chart focuses on Kubernetes application orchestration and persistent storage. A functional WordPress installation also requires a compatible database and secure database credentials.

The updated configuration has passed local Helm validation but has not been redeployed to AWS following the portfolio security improvements.

The version-specific WordPress image tag improves deployment consistency but is not an immutable image digest.

## Future Improvements

- Integrate Amazon RDS for managed database services.
- Implement AWS Secrets Manager for credential management.
- Configure HTTPS and TLS certificates.
- Implement automated CI/CD pipelines using Jenkins or GitHub Actions.
- Add Prometheus and Grafana monitoring.
- Implement automated vulnerability scanning.
- Pin container images using immutable digests.
- Evaluate shared storage and database architecture for high availability.
- Implement automated backup and disaster recovery strategies.

## Skills Demonstrated

- Cloud Infrastructure Management
- Amazon EKS Administration
- Kubernetes Container Orchestration
- Helm Chart Development
- Docker Container Management
- Persistent Storage Configuration
- Cloud Networking
- Resource Management
- Cloud Security Fundamentals
- YAML Configuration
- Infrastructure Troubleshooting
- Technical Documentation
- Git Version Control

## Key Takeaways

This project strengthened my understanding of how AWS, Kubernetes, Helm, and container technologies work together to deploy and manage cloud-native applications.

It also reinforced the importance of persistent storage, resource management, security configuration, application health monitoring, and infrastructure validation.

My hands-on experience with this project contributes to my continued professional development in Cloud Engineering and DevOps.

## Author

**Dwayne Bulls**

Cloud Engineering | DevOps | AWS | Kubernetes | Infrastructure Automation | CompTIA Security+

GitHub: https://github.com/dwaynebulls13-stack
