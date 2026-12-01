# CloudOps Boutique — Online Boutique on CloudOps AI Platform

This repository contains the application layer for the [CloudOps AI](https://github.com/Rolgan4/cloudops-ai) platform project. It deploys Google's [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) microservices demo application to Amazon EKS via Helm charts and Argo CD, using a GitOps workflow where all changes flow through pull requests and are applied automatically by Argo CD on merge.

---

## Overview

| Item | Detail |
|---|---|
| Application | Google Online Boutique (11 microservices) |
| Deployment target | Amazon EKS (ap-southeast-2) |
| Delivery method | Argo CD (GitOps, pull-based) |
| Packaging | Helm |
| Platform repo | [cloudops-ai](https://github.com/Rolgan4/cloudops-ai) |

## Deployment

> Coming soon — Helm values, Argo CD Application manifests, and step-by-step deployment instructions will be added here.

## Chaos Scenarios

> Coming soon — chaos experiments (pod failure, network partition, node drain) using the `chaos/` directory will be documented here.

## License

MIT
