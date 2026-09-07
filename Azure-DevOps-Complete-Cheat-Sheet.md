# 🚀 Azure DevOps — Complete Concepts & Commands Cheat Sheet

> GitHub-ready reference for Cloud Engineers, DevOps Engineers, SREs and Azure Administrators.  
> Covers Azure DevOps from **Basic → Intermediate → Advanced**, with practical examples, YAML, Git, Azure CLI, PowerShell, Terraform, security, Docker, ACR, AKS, Helm, GitOps, monitoring and troubleshooting.

## 📚 Table of Contents

- [1. Azure DevOps Fundamentals](#1-azure-devops-fundamentals)
- [2. Core Terminology](#2-core-terminology)
- [3. Organizations, Projects & Teams](#3-organizations-projects--teams)
- [4. Azure Boards](#4-azure-boards)
- [5. Agile, Scrum & Kanban](#5-agile-scrum--kanban)
- [6. Azure Repos](#6-azure-repos)
- [7. Git Fundamentals](#7-git-fundamentals)
- [8. Branching Strategies](#8-branching-strategies)
- [9. Pull Requests & Branch Policies](#9-pull-requests--branch-policies)
- [10. Azure Pipelines](#10-azure-pipelines)
- [11. CI/CD](#11-cicd)
- [12. YAML Pipelines](#12-yaml-pipelines)
- [13. Triggers](#13-triggers)
- [14. Variables, Parameters & Expressions](#14-variables-parameters--expressions)
- [15. Templates](#15-templates)
- [16. Agents & Agent Pools](#16-agents--agent-pools)
- [17. Artifacts](#17-artifacts)
- [18. Azure Artifacts](#18-azure-artifacts)
- [19. Environments](#19-environments)
- [20. Approvals & Checks](#20-approvals--checks)
- [21. Deployment Strategies](#21-deployment-strategies)
- [22. Service Connections](#22-service-connections)
- [23. Identity, RBAC & Permissions](#23-identity-rbac--permissions)
- [24. Secrets Management](#24-secrets-management)
- [25. Azure Key Vault](#25-azure-key-vault)
- [26. Infrastructure as Code](#26-infrastructure-as-code)
- [27. Terraform + Azure DevOps](#27-terraform--azure-devops)
- [28. Bicep & ARM](#28-bicep--arm)
- [29. Azure CLI & PowerShell](#29-azure-cli--powershell)
- [30. Docker & Container CI/CD](#30-docker--container-cicd)
- [31. Azure Container Registry](#31-azure-container-registry)
- [32. Kubernetes & AKS](#32-kubernetes--aks)
- [33. Helm](#33-helm)
- [34. GitOps](#34-gitops)
- [35. DevSecOps](#35-devsecops)
- [36. Testing](#36-testing)
- [37. Monitoring & Observability](#37-monitoring--observability)
- [38. Networking](#38-networking)
- [39. Multi-Environment Architecture](#39-multi-environment-architecture)
- [40. Advanced Pipeline Concepts](#40-advanced-pipeline-concepts)
- [41. Reliability & Performance](#41-reliability--performance)
- [42. Troubleshooting](#42-troubleshooting)
- [43. Useful Commands](#43-useful-commands)
- [44. Production CI/CD Architecture](#44-production-cicd-architecture)
- [45. Interview Checklist](#45-interview-checklist)
- [46. Learning Roadmap](#46-learning-roadmap)

---

# 1. Azure DevOps Fundamentals

Azure DevOps is a set of development and delivery services used to plan work, manage source code, build and test applications, and automate deployments.

Azure DevOps is Microsoft's platform for planning, source control, CI/CD, testing and package management.

```text
PLAN → CODE → BUILD → TEST → PACKAGE → DEPLOY → MONITOR → FEEDBACK
```

Core services:

| Service | Purpose |
|---|---|
| Azure Boards | Work tracking |
| Azure Repos | Git/TFVC source control |
| Azure Pipelines | CI/CD |
| Azure Test Plans | Testing |
| Azure Artifacts | Package management |

---

# 2. Core Terminology

Core terminology provides the vocabulary used throughout Azure DevOps. These terms describe the people, work items, source code, automation, and deployment resources used in a DevOps workflow.

| Term | Meaning |
|---|---|
| Organization | Top-level Azure DevOps boundary |
| Project | Container for DevOps resources |
| Team | Group working on project work |
| Repository | Source-code repository |
| Work Item | Trackable unit of work |
| Pipeline | Automated workflow |
| Stage | Major pipeline phase |
| Job | Collection of steps executed by an agent |
| Step | Individual operation |
| Task | Reusable pipeline action |
| Agent | Machine executing pipeline work |
| Agent Pool | Collection of agents |
| Artifact | Build/package output |
| Environment | Deployment target/context |
| Service Connection | Authenticated external-service connection |
| Variable | Configuration/runtime value |
| Parameter | Pipeline/template input |
| Template | Reusable YAML |
| Approval | Manual authorization |
| Check | Deployment condition |
| Feed | Package repository |
| PR | Pull Request |

---

# 3. Organizations, Projects & Teams

An Azure DevOps organization is the top-level container for projects. A project groups related work, repositories, pipelines, boards, and other resources, while teams organize people and work within a project.

```text
Azure DevOps Organization
├── Project A
│   ├── Boards
│   ├── Repos
│   ├── Pipelines
│   ├── Test Plans
│   └── Artifacts
└── Project B
```

**Organization:** users, projects, policies and billing boundary.

**Project:** logical workspace containing boards, repos, pipelines, tests and artifacts.

**Team:** group with its own work/backlog views.

---

# 4. Azure Boards

Azure Boards is the Azure DevOps work-tracking service. It helps teams plan, prioritize, track, and report work using backlogs, work items, boards, queries, and dashboards.

Common work items:

```text
Epic
  ↓
Feature
  ↓
User Story
  ↓
Task
```

Common types:

- Epic
- Feature
- User Story
- Task
- Bug
- Issue

### User Story

```text
As a <user>
I want <capability>
So that <business value>
```

### Acceptance Criteria

Defines what must be true for the story to be considered complete.

### Backlog

Prioritized work waiting to be implemented.

### Sprint

Time-boxed iteration.

### Queries

Filter work items, for example:

```text
State = Active
Assigned To = Me
Work Item Type = Bug
Priority = 1
```

### Dashboards

Can display sprint progress, queries, build status and delivery metrics.

---

# 5. Agile, Scrum & Kanban

Agile is an approach to delivering software in small, frequent increments. Scrum and Kanban are two commonly used ways to organize Agile work and manage the flow from planning to delivery.

## Scrum

```text
Product Backlog
      ↓
Sprint Planning
      ↓
Sprint
      ↓
Daily Scrum
      ↓
Review
      ↓
Retrospective
```

## Kanban

```text
To Do → Doing → Review → Done
```

Important terms:

- WIP — Work In Progress
- Velocity
- Burndown
- Sprint
- Backlog
- Definition of Done
- Acceptance Criteria

---

# 6. Azure Repos

Azure Repos is the source-control service in Azure DevOps. It provides Git repositories for storing code and supports collaboration through branches, commits, pull requests, and code reviews.

Azure Repos provides source control.

```text
Git
TFVC
```

Modern DevOps projects generally use Git.

Repository concepts:

```text
Repository
├── Branches
├── Commits
├── Tags
├── Pull Requests
└── History
```

---

# 7. Git Fundamentals

Git is a distributed version-control system used to track changes to source code. It lets developers work on branches, record changes as commits, collaborate, and safely undo or integrate changes.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

git clone <repo-url>
git status

git switch -c feature/login
git add .
git commit -m "Add login feature"
git push -u origin feature/login

git fetch --all
git pull
git log --oneline --graph --all
```

### Merge

```bash
git switch main
git merge feature/login
```

### Rebase

```bash
git switch feature/login
git rebase main
```

### Stash

```bash
git stash
git stash list
git stash pop
```

### Revert

```bash
git revert <commit>
```

### Reset

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

> Use `reset --hard` carefully because it can discard local changes.

### Tag

```bash
git tag v1.0.0
git push origin v1.0.0
```

---

# 8. Branching Strategies

A branching strategy defines how branches are created, used, merged, and maintained in a Git repository. The strategy should make collaboration, releases, hotfixes, and code integration predictable.

## Feature Branching

```text
main
├── feature/login
├── feature/payment
└── feature/profile
```

## GitFlow

```text
main
develop
feature/*
release/*
hotfix/*
```

## Trunk-Based Development

```text
main
├── short-lived branch
├── short-lived branch
└── short-lived branch
```

For many modern CI/CD teams, short-lived branches and frequent integration reduce merge complexity.

---

# 9. Pull Requests & Branch Policies

A Pull Request is a request to merge changes from one branch into another after review and validation. Branch policies are rules that protect important branches by requiring checks such as reviewers or successful builds.

Typical flow:

```text
Feature Branch
      ↓
Pull Request
      ↓
Build Validation
      ↓
Code Review
      ↓
Branch Policies
      ↓
Merge
```

Branch policies can require:

- Minimum reviewers
- Build validation
- Linked work items
- Comment resolution
- Required status checks
- Approved merge strategy

Best practices:

- Keep PRs small.
- Link work items.
- Require CI validation.
- Never commit secrets.
- Protect production branches.

---

# 10. Azure Pipelines

Azure Pipelines is the Azure DevOps service for automating software build, test, packaging, and deployment workflows.

Azure Pipelines automates:

```text
Build
Test
Package
Deploy
```

Pipeline styles:

```text
YAML
Classic
```

For modern projects, YAML is usually preferred because pipeline definitions live with the source code.

---

# 11. CI/CD

CI/CD is the practice of automating the path from source-code changes to validated and deployable software. Continuous Integration focuses on frequently integrating and testing changes, while delivery and deployment automate later release steps.

## Continuous Integration

```text
Commit
 ↓
Build
 ↓
Unit Test
 ↓
Package
```

## Continuous Delivery

Validated changes are continuously kept ready for controlled deployment.

## Continuous Deployment

Validated changes automatically reach production.

```text
Commit → Build → Test → Deploy
```

---

# 12. YAML Pipelines

A YAML pipeline is a pipeline defined as code in a YAML file. It describes triggers, stages, jobs, tasks, variables, and deployment behavior in a version-controlled format.

Basic:

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Hello Azure DevOps"
    displayName: "Hello"
```

## Stages

A stage is a logical major phase of a pipeline, such as Build, Test, or Deploy. Stages help organize workflow boundaries, dependencies, approvals, and environment progression.

```yaml
stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - script: echo "Building"

  - stage: Deploy
    dependsOn: Build
    jobs:
      - job: DeployJob
        steps:
          - script: echo "Deploying"
```

## Jobs

A job is a collection of steps that executes on an agent. Jobs can run sequentially or in parallel and are commonly used to divide work within a stage.

```yaml
jobs:
  - job: Build
    steps:
      - script: echo "Build"
```

## Tasks

A task is a predefined pipeline action that performs a specific operation, such as running a script, publishing an artifact, or deploying to Azure.

```yaml
steps:
  - task: Bash@3
    inputs:
      targetType: inline
      script: |
        echo "Hello"
```

---

# 13. Triggers

A trigger determines when an Azure Pipeline should run automatically. Triggers can start pipelines because of code changes, pull requests, schedules, or activity in another pipeline or resource.

## CI

A continuous-integration trigger starts a pipeline when matching source-code changes are pushed to the repository.

```yaml
trigger:
  branches:
    include:
      - main
      - develop
```

## PR

A pull-request trigger runs pipeline validation when a pull request is created or updated, helping detect problems before code is merged.

```yaml
pr:
  branches:
    include:
      - main
```

## Disable CI

Disabling CI prevents a pipeline from automatically starting because of source-code changes. The pipeline can still be run by another configured trigger or manually.

```yaml
trigger: none
```

## Scheduled

A scheduled trigger starts a pipeline at defined times regardless of whether a code change occurred.

```yaml
schedules:
  - cron: "0 0 * * *"
    displayName: Nightly
    branches:
      include:
        - main
    always: true
```

Azure Pipelines schedule cron expressions are evaluated in UTC.

---

# 14. Variables, Parameters & Expressions

Variables store values that can be reused during pipeline execution, while parameters are inputs evaluated when a pipeline is expanded. Expressions and conditions control how Azure DevOps evaluates those values and decides what runs.

## Variables

A pipeline variable is a named value that can be referenced during pipeline execution. Variables are useful for configuration that may change between runs or environments.

```yaml
variables:
  environment: dev
  region: eastus
```

Use:

```yaml
steps:
  - script: echo "$(environment)"
```

## Parameters

A parameter is an input supplied when a YAML pipeline is expanded or invoked. Parameters are commonly used to make templates and pipeline structure reusable and configurable.

Parameters are evaluated during template expansion.

```yaml
parameters:
  - name: environment
    type: string
    default: dev
```

Use:

```yaml
${{ parameters.environment }}
```

## Expressions

Expressions are Azure Pipelines syntax used to evaluate values or make decisions dynamically during pipeline processing and execution.

```text
${{ }}   Template/compile-time
$[ ]     Runtime expression
$( )     Macro variable expansion
```

## Conditions

A condition determines whether a stage, job, or step should run. Conditions can depend on previous results, variables, expressions, and custom logic.

```yaml
condition: succeeded()
```

```yaml
condition: failed()
```

```yaml
condition: always()
```

Branch example:

```yaml
condition: and(
  succeeded(),
  eq(variables['Build.SourceBranch'], 'refs/heads/main')
)
```

## Common predefined variables

```text
$(Build.BuildId)
$(Build.BuildNumber)
$(Build.SourceBranch)
$(Build.SourceVersion)
$(Build.Repository.Name)
$(Build.ArtifactStagingDirectory)
$(System.TeamProject)
$(Agent.OS)
```

---

# 15. Templates

A pipeline template is a reusable YAML file containing common pipeline structure or steps. Templates reduce duplication and help teams standardize CI/CD across repositories and environments.

Recommended structure:

```text
azure-pipelines.yml
templates/
├── build.yml
├── test.yml
└── deploy.yml
```

Example:

```yaml
# templates/build.yml

parameters:
  - name: configuration
    type: string
    default: Release

steps:
  - script: echo "Configuration: ${{ parameters.configuration }}"
```

Use:

```yaml
steps:
  - template: templates/build.yml
    parameters:
      configuration: Release
```

Benefits:

- Reusability
- Standardization
- DRY pipelines
- Easier maintenance

---

# 16. Agents & Agent Pools

An agent is the compute machine that executes an Azure Pipeline job. An agent pool is a collection of available agents from which Azure DevOps can select an agent to run a job.

## Microsoft-hosted

A Microsoft-hosted agent is a temporary build machine managed by Microsoft. Azure DevOps provides the operating system image and commonly installed tools, and the agent is normally discarded after the job finishes.

```yaml
pool:
  vmImage: ubuntu-latest
```

Common images:

```text
ubuntu-latest
windows-latest
macos-latest
```

## Self-hosted

A self-hosted agent is a machine that you install and manage for Azure DevOps. You control its operating system, installed tools, network access, security, updates, and capacity.

You manage:

```text
OS
Network
Software
Security
Updates
Capacity
```

Useful when pipelines need access to private networks or custom tooling.

## Agent Pool

An agent pool is a group of agents registered with Azure DevOps and available to run pipeline jobs. A pipeline selects a pool, and Azure DevOps assigns an available compatible agent from that pool.

```text
Agent Pool
├── Agent 1
├── Agent 2
└── Agent 3
```

---

# 17. Artifacts

A pipeline artifact is a file or set of files produced by a pipeline and made available to later jobs, stages, or downstream processes. Artifacts allow build outputs to move through a CI/CD workflow without rebuilding them.

Pipeline artifacts transfer build outputs between stages/jobs.

Publish:

```yaml
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: '$(Build.ArtifactStagingDirectory)'
    artifact: 'drop'
```

Download:

```yaml
- task: DownloadPipelineArtifact@2
  inputs:
    artifact: drop
```

Recommended delivery principle:

```text
Build Once
   ↓
Immutable Artifact
   ↓
Deploy Same Artifact
   ↓
Promote
```

---

# 18. Azure Artifacts

Azure Artifacts is the package-management service in Azure DevOps. It provides feeds for publishing, storing, and consuming packages such as NuGet, npm, Maven, and Python packages.

Azure Artifacts provides package feeds.

Common ecosystems:

```text
NuGet
npm
Maven
Python
Universal Packages
```

Architecture:

```text
Project
  ↓
Feed
  ↓
Package
  ↓
Version
```

Typical flow:

```text
Build → Package → Publish Feed → Consume Package
```

---

# 19. Environments

An environment represents a deployment target or logical collection of deployment targets in Azure DevOps. Environments provide deployment history, approvals, checks, and control over where applications are released.

Typical environments:

```text
dev
qa
staging
production
```

Deployment:

```text
Build
 ↓
Dev
 ↓
QA
 ↓
Staging
 ↓
Production
```

Environments provide deployment history, resource tracking and controls such as approvals/checks.

---

# 20. Approvals & Checks

Approvals and checks are controls that must be satisfied before a pipeline can use a protected resource or proceed with a deployment. They are commonly used to add human approval and automated safety checks before production changes.

Used to protect deployments.

Common controls:

- Manual approvals
- Branch control
- Business hours
- REST/API checks
- Azure Function checks
- Required templates
- Exclusive locks
- Artifact checks

Example:

```text
Build
 ↓
Test
 ↓
Production Environment
 ↓
Approval
 ↓
Deploy
```

---

# 21. Deployment Strategies

A deployment strategy describes how a new application version is introduced to users. Common strategies include rolling, blue/green, canary, and recreate deployments, each offering different trade-offs for downtime, risk, and rollback.

## Rolling

A rolling deployment gradually replaces instances of the old version with the new version. It reduces the need to stop the entire application at once, but old and new versions may temporarily run together.

```text
Old Old Old
 ↓
New Old Old
 ↓
New New Old
 ↓
New New New
```

## Blue/Green

A blue/green deployment keeps two environments: one serving the current version and another running the new version. Traffic can be switched to the new environment after validation, making rollback relatively quick.

```text
Blue  = Current
Green = New

Traffic → Blue

Validate Green

Traffic → Green
```

Rollback:

```text
Traffic → Blue
```

## Canary

A canary deployment sends a small percentage of traffic or instances to the new version first. If the new version behaves correctly, exposure is increased gradually.

```text
1% → 10% → 25% → 50% → 100%
```

## Recreate

A recreate deployment stops or removes the existing version and then deploys the new version. It is simple but can cause downtime unless the architecture provides another available instance or environment.

```text
Stop old
 ↓
Deploy new
```

Can cause downtime.

---

# 22. Service Connections

A service connection is a securely configured connection that allows Azure DevOps pipelines to authenticate to an external service or Azure resource. It keeps connection details out of pipeline code and centralizes access control.

Service connections authenticate pipelines to external resources.

Examples:

```text
Azure Resource Manager
Docker Registry
Kubernetes
GitHub
```

Preferred modern Azure authentication where supported:

```text
Azure DevOps
   ↓
Workload Identity Federation / OIDC
   ↓
Microsoft Entra ID
   ↓
Azure Resource
```

Avoid unnecessary long-lived client secrets.

---

# 23. Identity, RBAC & Permissions

Identity and access controls determine who or what can access Azure DevOps and Azure resources and what actions they are allowed to perform. Authentication verifies identity; authorization and RBAC determine permissions.

## Authentication

Authentication is the process of proving the identity of a user, application, service, or pipeline.

```text
Who are you?
```

## Authorization

Authorization determines what an authenticated identity is allowed to do.

```text
What are you allowed to do?
```

## Azure RBAC

Azure role-based access control (RBAC) grants permissions to identities through roles at a defined Azure scope, such as a subscription, resource group, or resource.

Common roles:

```text
Reader
Contributor
Owner
```

Follow least privilege.

Azure DevOps permissions apply to resources such as:

- Projects
- Repositories
- Branches
- Pipelines
- Environments
- Service connections
- Variable groups
- Artifacts

---

# 24. Secrets Management

Secrets management is the practice of securely storing, accessing, rotating, and protecting sensitive values such as passwords, tokens, certificates, and connection strings.

Never hardcode:

```text
Passwords
API Keys
Tokens
Private Keys
Connection Strings
Client Secrets
```

Bad:

```yaml
password: "MyPassword123!"
```

Better:

```text
Pipeline
 ↓
Key Vault / secure variable
 ↓
Application
```

Preferred options:

- Azure Key Vault
- Secret variables
- Variable groups
- Managed identities
- Workload identity federation

---

# 25. Azure Key Vault

Azure Key Vault is an Azure service for securely storing and controlling access to secrets, cryptographic keys, and certificates. Pipelines and applications can retrieve secrets without hard-coding them in source code.

Stores:

```text
Secrets
Keys
Certificates
```

Typical integration:

```text
Azure DevOps
      ↓
Identity / Service Connection
      ↓
Key Vault
      ↓
Secret
```

Best practices:

- Least privilege
- Secret rotation
- Logging
- Monitoring
- Managed identity where appropriate
- Production separation

---

# 26. Infrastructure as Code

Infrastructure as Code (IaC) means defining infrastructure through version-controlled configuration files instead of creating resources manually. IaC makes infrastructure repeatable, reviewable, and automatable.

IaC defines infrastructure using version-controlled code.

Benefits:

```text
Repeatability
Consistency
Automation
Auditability
Version Control
```

Common Azure IaC:

```text
Terraform
Bicep
ARM Templates
Azure CLI
PowerShell
```

---

# 27. Terraform + Azure DevOps

Terraform is an Infrastructure as Code tool that uses configuration files to describe desired infrastructure. Azure DevOps can run Terraform through pipelines to plan, validate, apply, and manage infrastructure changes.

Recommended repository:

```text
terraform/
├── modules/
│   ├── vnet/
│   ├── vm/
│   └── storage/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
└── azure-pipelines.yml
```

Pipeline:

```text
Git Push
 ↓
terraform fmt
 ↓
terraform init
 ↓
terraform validate
 ↓
terraform plan
 ↓
Approval
 ↓
terraform apply
```

Example:

```yaml
steps:
  - script: terraform fmt -check
    displayName: Terraform Format

  - script: terraform init
    displayName: Terraform Init

  - script: terraform validate
    displayName: Terraform Validate

  - script: terraform plan
    displayName: Terraform Plan
```

Production principle:

```text
Plan → Review → Apply
```

---

# 28. Bicep & ARM

Bicep is Azure’s declarative infrastructure language designed to simplify Azure Resource Manager deployments. ARM templates are JSON-based declarative templates that describe Azure resources and their configuration.

## ARM

Azure Resource Manager (ARM) is Azure’s management layer for deploying and managing resources. ARM templates describe Azure infrastructure declaratively using JSON.

JSON-based Azure Resource Manager templates.

## Bicep

Bicep is a declarative language for defining Azure infrastructure with simpler syntax than raw ARM JSON templates.

Azure-native declarative IaC language.

Example:

```bicep
param location string = resourceGroup().location

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'examplestorage12345'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

Deployment workflow:

```text
Validate
 ↓
What-if
 ↓
Approval
 ↓
Deploy
```

---

# 29. Azure CLI & PowerShell

Azure CLI is a command-line tool for managing Azure resources and services. PowerShell is a scripting and automation environment that can use Azure modules to perform the same kinds of administrative and DevOps tasks.

## Azure CLI

Azure CLI is Microsoft’s cross-platform command-line interface for creating, configuring, querying, and managing Azure resources.

```bash
az login
az account show
az account list
az account set --subscription "<subscription>"
```

Resource groups:

```bash
az group list
az group create --name rg-dev --location eastus
```

Resources:

```bash
az resource list
az resource show --ids <resource-id>
```

VM:

```bash
az vm list -o table
az vm start --resource-group rg-dev --name vm01
az vm stop --resource-group rg-dev --name vm01
```

AKS:

```bash
az aks list -o table
az aks get-credentials   --resource-group rg-aks   --name aks-prod
```

## PowerShell

PowerShell is a command-line shell and scripting language used to automate administration and DevOps tasks. Azure PowerShell modules provide commands for managing Azure resources.

```powershell
Connect-AzAccount
Get-AzContext
Set-AzContext -Subscription "<subscription>"
Get-AzResourceGroup
Get-AzResource
Get-AzVM
Get-AzKeyVault
```

---

# 30. Docker & Container CI/CD

Docker is a platform for building and running applications as containers. Container CI/CD builds an image, tests and scans it, stores it in a registry, and deploys that image to a runtime environment.

Workflow:

```text
Git
 ↓
Build
 ↓
Test
 ↓
Docker Build
 ↓
Security Scan
 ↓
Push Image
 ↓
Deploy
```

Dockerfile:

```dockerfile
FROM nginx:alpine

COPY ./app /usr/share/nginx/html

EXPOSE 80
```

Commands:

```bash
docker build -t myapp:1.0 .
docker run -d -p 8080:80 myapp:1.0

docker tag myapp:1.0 myregistry.azurecr.io/myapp:1.0
docker push myregistry.azurecr.io/myapp:1.0
```

---

# 31. Azure Container Registry

Azure Container Registry (ACR) is a private Azure registry for storing and managing container images and related OCI artifacts. CI/CD pipelines commonly push versioned images to ACR before deploying them to services such as AKS.

ACR stores container images.

```text
Azure DevOps
      ↓
Docker Build
      ↓
Security Scan
      ↓
ACR
      ↓
AKS / App Service / Container Apps
```

Commands:

```bash
az acr login --name myregistry

az acr repository list   --name myregistry

az acr repository show-tags   --name myregistry   --repository myapp
```

Best practices:

- Version images.
- Avoid relying only on `latest`.
- Scan images.
- Use least privilege.
- Configure retention/cleanup.

---

# 32. Kubernetes & AKS

Kubernetes is a container-orchestration platform that manages containerized workloads across a cluster. Azure Kubernetes Service (AKS) is Azure’s managed Kubernetes service, reducing the operational work required to run the Kubernetes control plane.

CI/CD:

```text
Git
 ↓
Build
 ↓
Test
 ↓
Docker Image
 ↓
ACR
 ↓
AKS
```

Important objects:

```text
Pod
Deployment
ReplicaSet
Service
Ingress
ConfigMap
Secret
Namespace
DaemonSet
StatefulSet
Job
CronJob
HPA
NetworkPolicy
```

Commands:

```bash
kubectl get nodes
kubectl get pods
kubectl get pods -A
kubectl get svc
kubectl get deployments

kubectl describe pod <pod>
kubectl logs <pod>
kubectl logs -f <pod>

kubectl exec -it <pod> -- /bin/sh

kubectl apply -f deployment.yaml
kubectl delete -f deployment.yaml

kubectl get events --sort-by=.lastTimestamp
```

AKS credentials:

```bash
az aks get-credentials   --resource-group rg-aks   --name aks-prod
```

---

# 33. Helm

Helm is a package manager for Kubernetes. A Helm chart is a reusable package of Kubernetes resource definitions, and a release is an installed instance of a chart in a cluster.

Typical chart:

```text
mychart/
├── Chart.yaml
├── values.yaml
└── templates/
```

Commands:

```bash
helm install myapp ./mychart
helm upgrade myapp ./mychart
helm rollback myapp 1
helm list
helm uninstall myapp
```

Example values:

```yaml
image:
  repository: myregistry.azurecr.io/myapp
  tag: "1.0.0"

replicaCount: 3
```

---

# 34. GitOps

GitOps is an operating model in which Git stores the desired configuration for systems such as Kubernetes. An automated controller continuously compares desired state with actual state and reconciles differences.

Git becomes the desired-state source of truth.

```text
Developer
 ↓
Git
 ↓
GitOps Controller
 ↓
Kubernetes
```

Common tools:

```text
Flux
Argo CD
```

Core model:

```text
Git = Desired State
Cluster = Actual State
Controller = Reconciliation
```

---

# 35. DevSecOps

DevSecOps integrates security into the software development and delivery lifecycle rather than treating security as a final step. It combines development, operations, and automated security controls.

Security throughout SDLC:

```text
Plan
 ↓
Code Security
 ↓
Build
 ↓
Dependency Scan
 ↓
Container Scan
 ↓
IaC Scan
 ↓
Deploy
 ↓
Runtime Monitoring
```

Important terms:

| Term | Purpose |
|---|---|
| SAST | Static source-code analysis |
| DAST | Dynamic application testing |
| SCA | Dependency/security analysis |
| IaC Scan | Infrastructure security analysis |
| Container Scan | Image vulnerability analysis |
| Secret Scan | Detect exposed credentials |
| SBOM | Software Bill of Materials |
| Supply Chain Security | Protect dependencies/build artifacts |

---

# 36. Testing

Software testing verifies that an application behaves as expected and helps detect defects before and after deployment. Different test types validate different layers, from individual functions to complete user workflows.

Testing pyramid:

```text
        UI
       /     Integration
     /          Unit Tests
```

Types:

- Unit
- Integration
- API
- UI
- Smoke
- Regression
- Performance
- Security
- Acceptance

Azure Test Plans provides test plans, suites, test cases, manual testing and exploratory testing.

---

# 37. Monitoring & Observability

Monitoring collects information about system health and behavior, while observability helps engineers understand why a system behaves a certain way. Logs, metrics, and traces provide complementary views of a system.

Three pillars:

```text
Logs
Metrics
Traces
```

## Azure Monitor

Azure Monitor is Azure’s monitoring platform for collecting and analyzing metrics, logs, and other telemetry from Azure resources and applications.

Platform monitoring.

## Log Analytics

Log Analytics is the log-query and analysis capability used with Azure Monitor. It uses Kusto Query Language (KQL) to search and analyze collected log data.

KQL-based log analysis.

Example:

```kusto
AzureActivity
| where TimeGenerated > ago(1h)
| summarize count() by OperationNameValue
```

## Application Insights

Application Insights is an Azure Monitor feature for application performance monitoring and telemetry. It collects information such as requests, dependencies, exceptions, availability, and distributed traces.

Application telemetry:

```text
Requests
Dependencies
Exceptions
Availability
Performance
Distributed Tracing
```

## SLI / SLO / SLA

An SLI is a measured indicator of service behavior, an SLO is the target value for that indicator, and an SLA is a formal service commitment, often contractual.

```text
SLI = Measurement
SLO = Target
SLA = Contract
```

Example:

```text
SLI → availability
SLO → 99.9%
SLA → contractual commitment
```

---

# 38. Networking

Networking provides the connectivity, addressing, routing, name resolution, and traffic controls required for applications and Azure DevOps agents to communicate securely.

Important networking concepts for Azure DevOps:

```text
VNet
Subnet
NSG
Azure Firewall
Private Endpoint
Private DNS
VPN
ExpressRoute
Proxy
DNS
Routing
NAT
Load Balancer
Application Gateway
```

Private-resource architecture:

```text
Azure DevOps
      ↓
Self-hosted Agent
      ↓
VNet
 ┌────┼──────────┐
 ↓    ↓          ↓
AKS  Key Vault   ACR
```

Self-hosted agent considerations:

- DNS
- Routing
- NSGs
- Firewall
- Proxy
- Outbound connectivity
- Private endpoints
- Patch management
- Scaling

---

# 39. Multi-Environment Architecture

A multi-environment architecture separates application delivery into environments such as development, QA, staging, and production. This allows changes to be validated progressively while keeping production controlled.

Recommended:

```text
                    ┌── Dev
                    │
Git → Build → Test ─┼── QA
                    │
                    ├── Staging
                    │
                    └── Production
```

Example:

```yaml
stages:

- stage: Build
  jobs:
  - job: Build
    steps:
    - script: echo "Build"

- stage: Dev
  dependsOn: Build
  jobs:
  - job: Deploy
    steps:
    - script: echo "Deploy Dev"

- stage: Production
  dependsOn: Dev
  condition: succeeded()
  jobs:
  - deployment: DeployProd
    environment: production
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploy Production"
```

---

# 40. Advanced Pipeline Concepts

Advanced pipeline features provide more control over complex CI/CD workflows, including parallel test matrices, deployment jobs, output values, pipeline resources, multiple repositories, and conditional execution.

## Matrix

A matrix strategy runs the same job multiple times with different combinations of configuration values, such as operating systems or runtime versions.

```yaml
strategy:
  matrix:
    linux:
      imageName: ubuntu-latest
    windows:
      imageName: windows-latest
```

## Deployment Job

A deployment job is a specialized Azure Pipelines job designed for deploying to an environment and tracking the deployment.

```yaml
jobs:
- deployment: Deploy
  environment: production
  strategy:
    runOnce:
      deploy:
        steps:
        - script: echo "Deploy"
```

## Output Variables

Output variables are values produced by one job or stage and explicitly exposed so that later jobs or stages can consume them.

Used to pass values between jobs/stages with the appropriate output-variable syntax and scope.

## Pipeline Resources

Pipeline resources let a pipeline reference external resources, such as another pipeline, repository, package, or container, and can be used to trigger or consume them.

Allow pipelines to consume or trigger from other pipeline/resource definitions.

## Multi-Repository Checkout

Multi-repository checkout allows a pipeline to retrieve source or shared templates from more than one repository in the same run.

```yaml
resources:
  repositories:
  - repository: templates
    type: git
    name: Shared/pipeline-templates
```

## Conditions

A condition determines whether a stage, job, or step should run. Conditions can depend on previous results, variables, expressions, and custom logic.

```yaml
condition: succeeded()
```

```yaml
condition: and(
  succeeded(),
  eq(variables['Build.SourceBranch'], 'refs/heads/main')
)
```

---

# 41. Reliability & Performance

Reliability and performance practices keep pipelines and applications dependable, responsive, and efficient. They include appropriate timeouts, retries, caching, resource sizing, monitoring, and failure-handling strategies.

Pipeline optimization:

```text
Caching
Parallel Jobs
Incremental Builds
Artifact Reuse
Dependency Caching
Efficient Docker Layers
```

Example cache:

```yaml
- task: Cache@2
  inputs:
    key: 'npm | "$(Agent.OS)" | package-lock.json'
    restoreKeys: |
      npm | "$(Agent.OS)"
    path: $(Pipeline.Workspace)/.npm
```

Reliability patterns:

```text
Timeouts
Retries
Health Checks
Rollback
Canary
Blue/Green
Monitoring
Alerts
```

Retries should be bounded and use appropriate backoff; do not blindly retry non-idempotent operations.

---

# 42. Troubleshooting

Troubleshooting is the systematic process of identifying, isolating, and resolving failures. Good troubleshooting uses symptoms, logs, error messages, recent changes, and controlled tests to determine the root cause.

## Pipeline does not start

Check:

```text
YAML
Trigger
Agent Pool
Agent Availability
Permissions
Pipeline Authorization
```

## Authentication failure

Check:

```text
Service Connection
Tenant
Subscription
Identity
RBAC
Federated Credential
```

## Terraform failure

```bash
terraform fmt -check
terraform init
terraform validate
terraform plan
```

Check:

```text
Backend
Provider
Credentials
State
Locking
Permissions
Variables
```

## Docker push failure

Check:

```text
ACR Login
RBAC
Repository
Image Tag
Registry URL
Network
```

## AKS deployment failure

```bash
kubectl get nodes
kubectl get pods -A
kubectl describe pod <pod>
kubectl logs <pod>
kubectl get events --sort-by=.lastTimestamp
```

## Secret unavailable

Check:

```text
Variable Group Authorization
Key Vault Access
Identity
Service Connection
Secret Name
Variable Scope
```

## Dev works, Prod fails

Compare:

```text
Variables
Secrets
RBAC
Network
DNS
Configuration
Service Connections
Environment Checks
Infrastructure
```

---

# 43. Useful Commands

Useful commands are practical CLI, Git, Docker, Kubernetes, and Azure DevOps commands used to inspect, configure, build, deploy, and troubleshoot environments.

## Git

```bash
git status
git branch -a
git log --oneline --graph --all
git fetch --all --prune
git diff
git diff --staged
git remote -v
git show <commit>
git blame <file>
```

## Azure CLI

Azure CLI is Microsoft’s cross-platform command-line interface for creating, configuring, querying, and managing Azure resources.

```bash
az version
az account show
az account list
az group list
az resource list
az resource show --ids <resource-id>
```

Bicep what-if:

```bash
az deployment group what-if   --resource-group rg-dev   --template-file main.bicep
```

## Azure DevOps CLI

Install extension:

```bash
az extension add --name azure-devops
```

Configure:

```bash
az devops configure   --defaults   organization=https://dev.azure.com/ORG   project=PROJECT
```

Examples:

```bash
az repos list
az pipelines list
az pipelines run --name "My Pipeline"
```

## PowerShell

PowerShell is a command-line shell and scripting language used to automate administration and DevOps tasks. Azure PowerShell modules provide commands for managing Azure resources.

```powershell
Get-AzContext
Get-AzResourceGroup
Get-AzResource
Get-AzVM
Get-AzStorageAccount
Get-AzKeyVault
```

---

# 44. Production CI/CD Architecture

A production CI/CD architecture defines how code moves through source control, build, test, security validation, approvals, and deployment while maintaining reliability, security, traceability, and rollback capability.

```text
                         Azure Boards
                              │
                              ▼
Developer → PR → Azure Repos → CI Pipeline
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
          Unit Tests        SAST/SCA       IaC Scan
              │               │               │
              └───────────────┼───────────────┘
                              ▼
                         Build Artifact
                              │
                              ▼
                        Docker Build
                              │
                              ▼
                             ACR
                              │
                              ▼
                         Dev Deploy
                              │
                         Automated Tests
                              │
                              ▼
                       Staging Deploy
                              │
                       Approval / Checks
                              │
                              ▼
                      Canary Production
                              │
                              ▼
                 Azure Monitor / App Insights
                              │
                              ▼
                           Feedback
```

---

# 45. Interview Checklist

The interview checklist summarizes the concepts and practical areas that a Cloud or DevOps engineer should be comfortable explaining and demonstrating.

## ⭐ Beginner

- [ ] What is Azure DevOps?
- [ ] Organization vs Project
- [ ] Boards
- [ ] Repos
- [ ] Pipelines
- [ ] Artifacts
- [ ] Test Plans
- [ ] Git
- [ ] Branch
- [ ] Commit
- [ ] Pull Request
- [ ] CI/CD

## ⭐ Intermediate

- [ ] YAML
- [ ] Stages
- [ ] Jobs
- [ ] Steps
- [ ] Tasks
- [ ] Variables
- [ ] Variable Groups
- [ ] Parameters
- [ ] Templates
- [ ] Expressions
- [ ] Conditions
- [ ] Agent Pools
- [ ] Self-hosted Agents
- [ ] Service Connections
- [ ] Environments
- [ ] Approvals
- [ ] Checks
- [ ] Artifacts
- [ ] Terraform
- [ ] Key Vault
- [ ] Docker
- [ ] ACR

## ⭐ Advanced

- [ ] Multi-stage pipelines
- [ ] Multi-environment deployment
- [ ] Reusable templates
- [ ] Workload Identity Federation
- [ ] Managed Identity
- [ ] RBAC
- [ ] Private Endpoints
- [ ] Self-hosted agents in private networks
- [ ] AKS
- [ ] Helm
- [ ] GitOps
- [ ] Canary
- [ ] Blue/Green
- [ ] DevSecOps
- [ ] SAST
- [ ] DAST
- [ ] SCA
- [ ] IaC scanning
- [ ] Container scanning
- [ ] Secret scanning
- [ ] SBOM
- [ ] Azure Monitor
- [ ] Application Insights
- [ ] KQL
- [ ] Pipeline caching
- [ ] Artifact promotion
- [ ] Rollback
- [ ] Supply-chain security

---

# 46. Learning Roadmap

The learning roadmap organizes Azure DevOps concepts from beginner to advanced so they can be learned progressively and reinforced through hands-on projects.

```text
Azure Fundamentals
        ↓
Azure DevOps Fundamentals
        ↓
Git + Azure Repos
        ↓
Azure Boards
        ↓
Azure Pipelines
        ↓
YAML
        ↓
CI/CD
        ↓
Variables + Parameters
        ↓
Templates
        ↓
Agents + Pools
        ↓
Artifacts
        ↓
Service Connections
        ↓
Identity + Key Vault
        ↓
Azure CLI + PowerShell
        ↓
Terraform
        ↓
Docker + ACR
        ↓
AKS + Kubernetes
        ↓
Helm
        ↓
DevSecOps
        ↓
Monitoring
        ↓
GitOps
        ↓
Production CI/CD
```

---

# 🏆 Hands-On Projects

## Project 1 — Basic CI

```text
Azure Repos
 ↓
Pipeline
 ↓
Build
 ↓
Unit Test
 ↓
Artifact
```

## Project 2 — Multi-Environment CI/CD

```text
Git
 ↓
Build
 ↓
Dev
 ↓
QA
 ↓
Staging
 ↓
Production
```

Add:

```text
Variables
Templates
Environments
Approvals
Checks
Canary
```

## Project 3 — Terraform + Azure DevOps

```text
Git
 ↓
Terraform Validate
 ↓
Terraform Plan
 ↓
Approval
 ↓
Terraform Apply
 ↓
Azure Infrastructure
```

Include:

```text
VNet
Subnet
NSG
VM/App Service
Storage
Key Vault
```

## Project 4 — Docker + ACR + AKS

```text
Git
 ↓
Pipeline
 ↓
Docker Build
 ↓
Security Scan
 ↓
ACR
 ↓
AKS
 ↓
Monitoring
```

## Project 5 — Production DevSecOps

```text
PR
 ↓
Branch Policies
 ↓
CI
 ├── Unit Test
 ├── SAST
 ├── SCA
 ├── Secret Scan
 └── IaC Scan
 ↓
Artifact
 ↓
Dev
 ↓
Automated Tests
 ↓
Staging
 ↓
Approval
 ↓
Canary Production
 ↓
Monitoring
 ↓
Full Production
```

---

# 🔥 Azure DevOps Golden Rules

```text
1. Everything as Code
2. Build Once, Deploy Many
3. Keep pipeline definitions in Git
4. Use reusable templates
5. Protect production branches
6. Follow least privilege
7. Prefer federated identity over long-lived secrets
8. Never hardcode credentials
9. Use Key Vault for secrets
10. Scan code, dependencies, IaC and containers
11. Separate environments
12. Protect production with approvals/checks
13. Make deployments observable
14. Have a rollback strategy
15. Automate testing
16. Keep artifacts versioned and reproducible
17. Prefer short-lived branches
18. Treat infrastructure as code
19. Monitor pipelines and applications
20. Design for failure and recovery
```

---

# 📌 Final Mental Model

```text
                    AZURE DEVOPS
                         │
       ┌─────────────────┼─────────────────┐
       │                 │                 │
      PLAN              CODE             DELIVER
       │                 │                 │
    Boards             Repos           Pipelines
                                           │
                              ┌────────────┼────────────┐
                              │            │            │
                            Build         Test        Deploy
                              │            │            │
                              └────────────┼────────────┘
                                           │
                                       Artifacts
                                           │
                              ┌────────────┼────────────┐
                              │            │            │
                             Dev         Staging       Prod
                                           │
                                    Approvals/Checks
                                           │
                                        Monitor
                                           │
                                        Feedback
```

> **Core principle:** A strong Azure DevOps engineer understands the complete delivery lifecycle — **Plan → Code → Build → Test → Secure → Package → Deploy → Observe → Improve**.
