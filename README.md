# CloudEagle DevOps Assignment — sync-service

## Overview

This repository contains the DevOps design deliverables for the **sync-service**, a Spring Boot backend that connects to MongoDB and is deployed across QA, Staging, and Production environments on GCP.

## Repository Structure

```
├── docs/
│   ├── ci-cd-design.md          # Part 1 – CI/CD pipeline design
│   └── infrastructure-design.md # Part 2 – Infrastructure design + architecture diagram
├── pipeline/
│   └── Jenkinsfile              # Declarative Jenkins pipeline (skeleton)
├── diagrams/
│   ├── cicd-pipeline.svg        # CI/CD pipeline architecture diagram
│   └── gcp-infrastructure.svg   # GCP infrastructure architecture diagram
├── sync-service-hello-world/
│   └── sample microservice
└── README.md
```

## Deliverables

| # | Deliverable | File |
|---|-------------|------|
| 1 | CI/CD Design Document | [`docs/ci-cd-design.md`](docs/ci-cd-design.md) |
| 2 | Jenkinsfile | [`pipeline/Jenkinsfile`](pipeline/Jenkinsfile) |
| 3 | Infrastructure Design + Architecture Diagram | [`docs/infrastructure-design.md`](docs/infrastructure-design.md) |
| 4 | CI/CD Pipeline Diagram | [`diagrams/cicd-pipeline.svg`](diagrams/cicd-pipeline.svg) |
| 5 | GCP Infrastructure Diagram | [`diagrams/gcp-infrastructure.svg`](diagrams/gcp-infrastructure.svg) |

## Quick Start

To view the Mermaid diagrams, open the Markdown files on GitHub or use a Mermaid-compatible viewer.

## Author

Ajith Kumar Shah

## Contact

- Email: ajithshah37@gmail.com
- Phone: +91 99627 48001
