# GCP Private Platform Reference Architecture

> **GCP private cloud platform reference design — hybrid networking, landing zones, IaC, and governance.**

[![Status](https://img.shields.io/badge/status-reference--architecture-blue)](https://github.com/gethepc/gcp-private-platform-reference)
[![Stack](https://img.shields.io/badge/stack-GCP%20%7C%20Terraform%20%7C%20VPC%20SC%20%7C%20Anthos-blue)](https://github.com/gethepc/gcp-private-platform-reference)

---

## Overview

This reference architecture documents a **GCP-based private platform** designed for enterprise use cases requiring:
- Hybrid connectivity to on-premises and other clouds
- Strong network isolation and data residency controls
- Centralised governance, identity, and security posture
- IaC-driven, auditable infrastructure provisioning

Designed as part of a hybrid cloud programme at a **global utility and IoT enterprise**.

---

## Architecture

```
┌──────────────────────────────────────────────────────┐
│              GCP Organisation                         │
│  ┌────────────────────────────────────────────────┐  │
│  │           Folder Hierarchy                     │  │
│  │  Platform │ Workloads │ Sandbox                │  │
│  └────────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────────┤
│              Shared VPC (Host Project)               │
│  Subnet-1 (prod) │ Subnet-2 (nonprod) │ Subnet-3 DMZ │
├──────────────────────────────────────────────────────┤
│         Hybrid Connectivity                          │
│  Cloud Interconnect / VPN → On-Prem / Azure          │
├──────────────────────────────────────────────────────┤
│         Security Controls                            │
│  VPC Service Controls │ Cloud Armor │ IAM + Org Policy│
└──────────────────────────────────────────────────────┘
```

---

## Key Design Areas

### 1. Resource Hierarchy

| Level | Purpose |
|---|---|
| Organisation | Root — billing, audit, org policies |
| Folder: Platform | Shared services (DNS, logging, connectivity) |
| Folder: Workloads | Production and non-production projects |
| Folder: Sandbox | Dev experimentation with cost guardrails |

### 2. Networking

- **Shared VPC** — centralised network management, subnets shared to service projects
- **Cloud NAT** — outbound internet without public IPs on compute
- **Cloud DNS** — private zones for internal name resolution
- **Cloud Interconnect / HA VPN** — hybrid connectivity to on-prem and Azure
- **Firewall policies** — hierarchical, applied at folder level

### 3. Security

- **VPC Service Controls** — data perimeters around sensitive services (BigQuery, GCS, etc.)
- **Organisation Policies** — enforce allowed regions, restrict public IP, disable service account key creation
- **IAM** — groups-based, least privilege; no individual bindings at project level
- **Cloud Armor** — WAF for internet-facing workloads
- **BeyondCorp / IAP** — zero-trust access for internal tools

### 4. Observability

- **Cloud Logging** — centralised log sink to BigQuery + Cloud Storage
- **Cloud Monitoring** — metrics, dashboards, alert policies
- **Security Command Center** — threat detection and compliance findings
- **Audit logs** — data access and admin activity logs retained per compliance requirement

### 5. IaC Strategy

| Tool | Usage |
|---|---|
| Terraform | All platform infrastructure (org, folders, projects, networking) |
| Cloud Build / GitHub Actions | CI/CD pipelines for IaC |
| Org Policy | Guardrails enforced at org and folder level |
| Config Connector | Kubernetes-native GCP resource management (optional) |

---

## Certifications Backing This Design

- Google Cloud Professional Cloud Architect
- Google Cloud Professional Machine Learning Engineer
- Google Cloud Security Professional

---

## Repository Structure

```
gcp-private-platform-reference/
├── docs/
│   ├── resource-hierarchy.md
│   ├── networking-design.md
│   ├── security-design.md
│   ├── iac-strategy.md
│   └── observability.md
├── assets/
│   └── gcp-architecture-diagram.png
├── examples/
│   ├── shared-vpc-terraform/
│   └── org-policy-examples.tf
└── README.md
```

---

## Author

**Prashant Chauhan** — Designed · Architected · Deployed  
Google Cloud Professional Architect | Machine Learning Engineer | Security Professional  
GitHub: [@gethepc](https://github.com/gethepc)  
LinkedIn: [prashant-chauhan-2b5a0b11](https://www.linkedin.com/in/prashant-chauhan-2b5a0b11/)
