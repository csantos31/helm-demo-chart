# Helm Demo Chart

[![Helm Version](https://img.shields.io/badge/Helm-3.15.0-blue?logo=helm)](https://helm.sh)
[![Chart Repository](https://img.shields.io/badge/Helm%20Repo-gh--pages-success?logo=github)](https://csantos31.github.io/helm-demo-chart/)
[![ArgoCD Ready](https://img.shields.io/badge/GitOps-ArgoCD%20Ready-blue?logo=argo)](https://argo-cd.readthedocs.io)

---

This repository contains a Helm Chart used to deploy the [Helm Demo Application](https://github.com/csantos31/helm-demo-application) onto a Kubernetes cluster.

The project demonstrates how to package, version, and publish a Helm chart that references a Docker image hosted on **GitHub Container Registry (GHCR)**.

---

## 🧩 Overview

This chart serves as an example of Kubernetes deployment automation with Helm.  
It defines the Kubernetes resources required to run the React application built and containerized in the companion repository.

---

## 🛠️ Tech Stack

- **Helm 3**
- **Kubernetes**
- **GitHub Pages** (for hosting the chart repository)
- **GitHub Container Registry (GHCR)**

---

## 📂 Chart Structure
```
helm-demo-chart/
├── charts/ # (Optional) Dependencies
├── templates/ # Kubernetes manifest templates
│ ├── deployment.yaml
│ ├── service.yaml
│ └── _helpers.tpl
├── Chart.yaml # Metadata about the chart
├── values.yaml # Default values (image, replicas, ports, etc.)
└── index.yaml # Generated index for GitHub Pages (Helm repo)
```

---

## 🧱 Configuration

The chart’s `values.yaml` file references the Docker image published from the application repository:

```yaml
image:
  repository: ghcr.io/csantos31/helm-demo-application
  tag: latest
  pullPolicy: IfNotPresent
```

---
You can customize parameters such as:

* replicaCount
* service.type
* service.port
* resources
* image.tag

---
## 🚀 Installation

To install this chart into your cluster:
```bash
helm repo add helm-demo https://csantos31.github.io/helm-demo-chart/
helm repo update
helm install demo helm-demo/helm-demo-chart
```

To uninstall:
```
helm uninstall demo
```

---
## 🌐 Publishing via GitHub Pages

This repository is configured to serve as a public Helm repository by enabling GitHub Pages on the gh-pages branch.

When new chart versions are packaged with:

```
helm package .
helm repo index .
```
and pushed to GitHub, they automatically become available for Helm installations via your published index.

---

## 🔄 CI/CD Integration

This chart can be easily integrated with ArgoCD or other GitOps tools to automate deployments whenever a new image is built and pushed to GHCR.

## 📚 Learnings & Goals

* Learned how to create and structure a Helm chart.
* Automated chart publication using GitHub Pages.
* Linked application container images with Helm-based Kubernetes deployments.
* Demonstrated a full GitOps-ready setup for modern CI/CD workflows.