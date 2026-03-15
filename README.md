## Architecture

![EKS Architecture](images/architecture-complete.png)

# AWS EKS Kubernetes Cluster Deployment

This project demonstrates the provisioning and configuration of a **managed Kubernetes cluster on AWS using Amazon EKS**. The goal was to understand the infrastructure and orchestration components involved in running Kubernetes workloads in a cloud environment, and how AWS services interact to support containerized applications at scale.

Rather than simply launching a cluster through the console, the cluster was provisioned using the **command-line tool `eksctl`**, which automates the creation of the underlying infrastructure required for a fully functional EKS environment.

---

# Problem Statement

Modern applications are increasingly built using **containerized microservices**, which require orchestration platforms to manage deployment, scaling, and availability.

Running Kubernetes manually in cloud environments can be complex because it requires configuring multiple infrastructure components including networking, compute resources, and access control.

This project explores how **Amazon EKS simplifies Kubernetes operations** while still exposing the underlying infrastructure layers required to operate clusters reliably.

The objective was to:

* Provision a Kubernetes cluster using infrastructure automation tools
* Understand the relationship between **Kubernetes control planes and worker nodes**
* Examine how AWS services support Kubernetes cluster operations
* Explore the lifecycle and resilience behaviour of Kubernetes node groups

---

# Tools & Technologies Used

| Tool               | Purpose                                                      |
| ------------------ | ------------------------------------------------------------ |
| AWS EKS            | Managed Kubernetes service                                   |
| eksctl             | CLI tool for creating and managing EKS clusters              |
| AWS CloudFormation | Infrastructure provisioning used internally by eksctl        |
| AWS EC2            | Compute instances used as Kubernetes worker nodes            |
| IAM                | Access control and authentication between AWS and Kubernetes |
| kubectl            | Kubernetes command-line tool for cluster interaction         |

---

# Architecture
https://learn.nextwork.org/projects/static/aws-compute-eks1/architecture-complete.png


The deployed architecture consists of the following components:

### Kubernetes Control Plane

Managed by AWS EKS and responsible for:

* scheduling workloads
* maintaining cluster state
* managing API server interactions

### Node Group (Worker Nodes)

A node group of **EC2 instances** runs the actual container workloads. These nodes join the cluster and are responsible for executing application pods.

### Networking Layer

A **Virtual Private Cloud (VPC)** is created automatically to provide networking resources required for the cluster.

### Infrastructure Provisioning

When the cluster is created using `eksctl`, the tool generates **CloudFormation stacks** that deploy all required infrastructure resources including:

* VPC networking components
* EKS control plane
* EC2 node groups
* security groups

### High Availability Behaviour

The node group maintains a **desired node count**, ensuring that if a node fails or is deleted, a replacement instance is automatically provisioned.

---

# Key Observations

During the deployment process several important behaviours were observed:

### Infrastructure Automation

`eksctl` simplifies cluster creation by automatically generating and managing the required **CloudFormation templates** used to provision infrastructure resources.

### Kubernetes Desired State Model

When EC2 instances within the node group were manually terminated, the cluster automatically recreated new instances to maintain the defined node group size.

### IAM Access Mapping

Access to Kubernetes resources required mapping **AWS IAM identities to Kubernetes RBAC permissions** through IAM access entries.

### Cluster Provisioning Time

Cluster provisioning required approximately **30 minutes**, highlighting the complexity of the infrastructure being deployed behind the scenes.

---

# What I Learned

This project reinforced several key DevOps and SRE concepts:

* Kubernetes clusters rely heavily on **underlying infrastructure automation**
* Managed services like EKS reduce operational overhead while still exposing important infrastructure layers
* Understanding the relationship between **control planes, node groups, and compute resources** is essential for troubleshooting production clusters
* Infrastructure provisioning tools such as **CloudFormation and Terraform** are critical for creating reproducible environments
* Kubernetes operates using a **desired state model**, automatically reconciling infrastructure changes

---

# Future Improvements

Next steps for expanding this project include:

* Automating cluster provisioning using **Infrastructure as Code (Terraform)**
* Integrating cluster provisioning into a **CI/CD pipeline**
* Deploying containerized applications into the cluster
* Implementing **monitoring and observability tools** such as Prometheus and Grafana

---

# Repository Structure

```
aws-eks-kubernetes-cluster
│
├── README.md
└── legendary-aws-compute-eks1.pdf
```

---

# Author

Micah Okemeje
DevOps / Site Reliability Engineer
