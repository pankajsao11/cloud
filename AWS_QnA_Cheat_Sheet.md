# ☁️ AWS Interview Preparation --- Basic to Advanced

> Professional, GitHub-ready AWS interview preparation guide for Cloud,
> DevOps, and Infrastructure Engineers.

## 📚 Contents

-   AWS Fundamentals
-   Global Infrastructure
-   IAM & Security
-   VPC & Networking
-   EC2
-   Load Balancing
-   Auto Scaling
-   S3 & Storage
-   Databases
-   Serverless
-   Messaging & Events
-   Containers
-   Monitoring & Logging
-   DevOps & CI/CD
-   Systems Manager
-   Security Services
-   Backup & Disaster Recovery
-   Cost Optimization
-   Terraform & Infrastructure as Code
-   AWS CLI
-   Architecture Patterns
-   Troubleshooting
-   Scenario-Based Interview Questions
-   Rapid Revision
-   Hands-On Projects

------------------------------------------------------------------------

# ☁️ AWS Fundamentals

## What is AWS?

Amazon Web Services (AWS) is a cloud platform providing compute,
storage, networking, databases, security, monitoring, serverless,
containers, and other managed services.

## Cloud Service Models

  Model   Meaning                       Example
  ------- ----------------------------- ---------------------------
  IaaS    Infrastructure as a Service   EC2
  PaaS    Platform as a Service         Elastic Beanstalk
  SaaS    Software as a Service         Managed SaaS applications

## Deployment Models

  Model           Description
  --------------- ----------------------------------------------------
  Public Cloud    Infrastructure provided by a public cloud provider
  Private Cloud   Dedicated infrastructure
  Hybrid Cloud    On-premises + cloud
  Multi-Cloud     Multiple cloud providers

## Shared Responsibility Model

**AWS is responsible for security OF the cloud.**

Customer responsibilities vary by service and can include:

-   IAM configuration
-   Data protection
-   Application security
-   Guest OS patching on EC2
-   Network configuration
-   Encryption configuration

**Interview:** Who patches the OS in EC2?\
**Answer:** The customer is responsible for the guest operating system.

------------------------------------------------------------------------

# 🌍 AWS Global Infrastructure

### Region

A geographical AWS location containing multiple Availability Zones.

### Availability Zone

An isolated location within an AWS Region consisting of one or more data
centers.

### Edge Location

Locations used by services such as CloudFront to deliver content closer
to users.

``` text
Region
├── Availability Zone A
├── Availability Zone B
└── Availability Zone C
```

------------------------------------------------------------------------

# 🔐 IAM & Security

IAM controls who can access AWS, what they can access, and which actions
they can perform.

``` text
IAM
├── Users
├── Groups
├── Roles
├── Policies
└── Federation
```

### IAM User

Represents a human or application identity.

### IAM Group

Collection of IAM users.

### IAM Role

An identity that can be assumed temporarily.

Common uses:

-   EC2 → AWS services
-   Lambda → AWS services
-   Cross-account access
-   CI/CD pipelines

### IAM Policy

Example:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
```

### Best Practices

-   Enable MFA.
-   Avoid root account usage.
-   Follow least privilege.
-   Prefer roles over long-lived access keys.
-   Use Access Analyzer.
-   Separate environments/accounts where appropriate.

**Authentication:** Who are you?\
**Authorization:** What can you do?

------------------------------------------------------------------------

# 🌐 VPC & Networking

## VPC

A Virtual Private Cloud is a logically isolated network in AWS.

``` text
VPC
│
├── Public Subnet
│   ├── ALB
│   └── Public EC2
│
└── Private Subnet
    ├── Application EC2
    └── Database
```

## Important Components

-   CIDR
-   Subnet
-   Route Table
-   Internet Gateway
-   NAT Gateway
-   Security Group
-   Network ACL
-   VPC Endpoint
-   VPC Peering
-   Transit Gateway
-   DNS

### CIDR

Example:

``` text
10.0.0.0/16
```

### Public Subnet

A subnet whose route table provides a route to an Internet Gateway.

### Private Subnet

A subnet without a direct route to an Internet Gateway.

### Internet Gateway

Provides Internet connectivity when routing and addressing are
configured correctly.

### NAT Gateway

Allows private-subnet resources to initiate outbound Internet
connections without allowing unsolicited inbound connections.

### Route Table

Controls where network traffic is routed.

Examples:

``` text
0.0.0.0/0 → Internet Gateway
0.0.0.0/0 → NAT Gateway
```

### Security Group

Resource/ENI-level virtual firewall.

-   Stateful
-   Allow rules
-   No explicit deny rules
-   Can reference other security groups

### Network ACL

Subnet-level firewall.

-   Stateless
-   Allow and deny rules
-   Inbound and outbound rules
-   Rule-number evaluation

### Security Group vs NACL

  Feature      Security Group     NACL
  ------------ ------------------ ------------
  Scope        Resource/ENI       Subnet
  Stateful     Yes                No
  Allow        Yes                Yes
  Deny         No explicit deny   Yes
  Evaluation   Applicable rules   Rule order

### VPC Endpoints

Private connectivity to supported AWS services.

Types:

-   Gateway Endpoint
-   Interface Endpoint

### VPC Peering

Private connectivity between VPCs. Peering is not transitive.

### Transit Gateway

Centralized network hub connecting multiple VPCs and supported hybrid
connections.

``` text
             Transit Gateway
            /       |                Dev       QA       Prod
         VPC       VPC       VPC
```

------------------------------------------------------------------------

# 🌎 Route 53 & DNS

Important concepts:

-   Hosted Zone
-   Public Hosted Zone
-   Private Hosted Zone
-   A / AAAA
-   CNAME
-   Alias
-   MX
-   TXT
-   TTL
-   Health Checks

Routing policies:

-   Simple
-   Weighted
-   Latency-based
-   Failover
-   Geolocation
-   Geoproximity
-   Multi-value answer

------------------------------------------------------------------------

# 🖥️ Amazon EC2

EC2 provides virtual compute capacity.

## Important Concepts

-   AMI
-   Instance Type
-   Key Pair
-   EBS
-   Security Group
-   User Data
-   Instance Metadata
-   Elastic IP
-   Placement Groups
-   On-Demand
-   Reserved Instances
-   Savings Plans
-   Spot Instances

## Lifecycle

``` text
Pending
  ↓
Running
  ↓
Stopping → Stopped
  ↓
Terminating → Terminated
```

## User Data

``` bash
#!/bin/bash
yum update -y
yum install -y nginx
systemctl enable nginx
systemctl start nginx
```

## AMI

A template used to launch EC2 instances containing OS and block-device
configuration.

------------------------------------------------------------------------

# ⚖️ Elastic Load Balancing

## ALB

Application Load Balancer operates at Layer 7.

Supports:

-   HTTP/HTTPS
-   Host-based routing
-   Path-based routing
-   Header-based routing
-   Target groups

``` text
User
 ↓
Route 53
 ↓
ALB
 ↓
Target Group
 ↓
EC2 / ECS / Lambda
```

## NLB

Network Load Balancer operates primarily at Layer 4 and is designed for
high-performance network traffic.

## Gateway Load Balancer

Used to deploy and scale virtual network appliances.

------------------------------------------------------------------------

# 📈 Auto Scaling

An Auto Scaling Group maintains desired EC2 capacity.

Example:

``` text
Minimum  = 2
Desired  = 2
Maximum  = 6
```

Scaling approaches:

-   Manual
-   Dynamic
-   Scheduled
-   Predictive

Dynamic policies include:

-   Target tracking
-   Step scaling
-   Simple scaling

------------------------------------------------------------------------

# 🪣 Amazon S3

S3 is object storage.

## Concepts

-   Bucket
-   Object
-   Key
-   Versioning
-   Lifecycle
-   Replication
-   Encryption
-   Storage Classes
-   Bucket Policies
-   Object Lock
-   Event Notifications

## Storage Classes

-   S3 Standard
-   S3 Intelligent-Tiering
-   S3 Standard-IA
-   S3 One Zone-IA
-   S3 Glacier Instant Retrieval
-   S3 Glacier Flexible Retrieval
-   S3 Glacier Deep Archive

## Lifecycle

``` text
Standard
   ↓
Standard-IA
   ↓
Glacier
   ↓
Expiration
```

## Replication

-   Same-Region Replication
-   Cross-Region Replication

------------------------------------------------------------------------

# 💾 AWS Storage

  Service          Type        Typical Use
  ---------------- ----------- ------------------------------------
  S3               Object      Files, backups, static content
  EBS              Block       EC2 disks
  EFS              File        Shared Linux file system
  FSx              File        Managed specialized file systems
  Instance Store   Ephemeral   Temporary high-performance storage

------------------------------------------------------------------------

# 🗄️ Databases

## RDS

Managed relational database service supporting engines such as
PostgreSQL, MySQL, MariaDB, Oracle, and SQL Server.

### Multi-AZ

Primarily for high availability and failover.

### Read Replica

Primarily for read scaling.

``` text
Application
 ├── Write → Primary
 └── Read  → Read Replica
```

### Multi-AZ vs Read Replica

  Multi-AZ                      Read Replica
  ----------------------------- ----------------------------
  HA/failover                   Read scaling
  Standby                       Read traffic can be served
  Disaster/failure protection   Performance scaling

## DynamoDB

Managed NoSQL database.

Important concepts:

-   Partition Key
-   Sort Key
-   Item
-   Attribute
-   GSI
-   LSI
-   Streams
-   TTL
-   Provisioned Capacity
-   On-Demand Capacity

## ElastiCache

In-memory caching for low-latency workloads.

Use cases:

-   Sessions
-   Database caching
-   Frequently accessed data

------------------------------------------------------------------------

# ⚡ Serverless

## AWS Lambda

Runs code without managing servers.

Important concepts:

-   Function
-   Runtime
-   Handler
-   Memory
-   Timeout
-   Environment Variables
-   Layers
-   Versions
-   Aliases
-   Concurrency
-   Provisioned Concurrency
-   Event Sources

Maximum Lambda execution timeout:

``` text
15 minutes
```

## API Gateway

API management service supporting REST, HTTP, and WebSocket APIs.

Important concepts:

-   Resources
-   Methods
-   Stages
-   Deployments
-   Authorizers
-   Throttling
-   Caching
-   Usage Plans
-   API Keys
-   Integrations

### Serverless Architecture

``` text
Client
  ↓
API Gateway
  ↓
Lambda
  ↓
DynamoDB
```

### Throttling

Controls request rates to protect APIs and downstream systems.

------------------------------------------------------------------------

# 📨 Messaging & Events

## SQS

Managed message queue.

Use cases:

-   Decoupling
-   Asynchronous processing
-   Buffering

Types:

-   Standard
-   FIFO

## SNS

Pub/sub messaging service.

``` text
Publisher
   ↓
SNS Topic
 ├── SQS
 ├── Lambda
 └── HTTP/S
```

## SQS vs SNS

  SQS                                 SNS
  ----------------------------------- ------------------------------
  Queue                               Pub/Sub
  Consumers process queued messages   Fan-out to subscribers
  Pull-oriented consumption           Push delivery to subscribers

## EventBridge

Event-driven routing service.

``` text
AWS Event
   ↓
EventBridge
   ↓
Lambda / SQS / SNS / Other Target
```

------------------------------------------------------------------------

# 📦 Containers

## ECR

Container image registry.

## ECS

AWS container orchestration service.

Launch options:

-   EC2
-   Fargate

## EKS

Managed Kubernetes service.

### ECS vs EKS

  -----------------------------------------------------------------------
  ECS                                 EKS
  ----------------------------------- -----------------------------------
  AWS-native orchestration            Kubernetes

  Simpler for many AWS-native         Kubernetes ecosystem
  workloads                           

  Lower Kubernetes operational        Kubernetes portability/ecosystem
  overhead                            
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 📊 Monitoring & Logging

## CloudWatch

Used for:

-   Metrics
-   Logs
-   Alarms
-   Dashboards

Examples:

-   EC2 CPUUtilization
-   NetworkIn
-   NetworkOut
-   Lambda Invocations
-   Lambda Errors

## CloudWatch Alarm

``` text
CPU > 80%
   ↓
Alarm
   ↓
SNS / Scaling Action
```

## CloudTrail

Records AWS API activity for auditing and investigation.

## AWS Config

Records and evaluates resource configuration and compliance.

------------------------------------------------------------------------

# 🚀 DevOps & CI/CD

## CI

Continuous Integration:

``` text
Git Push
   ↓
Build
   ↓
Test
```

## CD

Continuous Delivery/Deployment:

``` text
Build
 ↓
Test
 ↓
Deploy
 ↓
Production
```

Common tools/services:

-   GitHub
-   GitHub Actions
-   Jenkins
-   AWS CodeBuild
-   AWS CodeDeploy
-   AWS CodePipeline
-   ECR
-   Terraform
-   CloudFormation

## Blue/Green

``` text
Load Balancer
 ├── Blue  → Current
 └── Green → New
```

Validate Green, then shift traffic.

## Canary

Gradually route traffic to the new version.

------------------------------------------------------------------------

# 🛠️ Systems Manager

Important capabilities:

-   Session Manager
-   Run Command
-   Patch Manager
-   Parameter Store
-   Automation
-   State Manager
-   Fleet Manager

Session Manager can provide shell/PowerShell access without exposing
inbound SSH/RDP ports when correctly configured.

------------------------------------------------------------------------

# 🛡️ Security Services

  Service           Purpose
  ----------------- ---------------------------
  IAM               Identity and access
  KMS               Encryption key management
  Secrets Manager   Secrets management
  WAF               Web application firewall
  Shield            DDoS protection
  GuardDuty         Threat detection
  Security Hub      Security findings/posture
  Inspector         Vulnerability management
  Macie             Sensitive data discovery
  CloudTrail        API auditing
  Config            Configuration/compliance

## KMS

Key management and cryptographic operations.

## Secrets Manager

Stores and manages sensitive values such as database credentials and API
secrets.

## WAF

Protects web applications and APIs using configurable web security
rules.

------------------------------------------------------------------------

# 💰 Cost Optimization

Important concepts:

-   Right-sizing
-   Auto Scaling
-   Spot Instances
-   Savings Plans
-   Reserved Instances
-   S3 Lifecycle
-   Intelligent-Tiering
-   Delete unused resources
-   EBS snapshot lifecycle
-   Cost Explorer
-   AWS Budgets
-   Trusted Advisor

``` text
Identify
   ↓
Measure
   ↓
Right-size
   ↓
Automate
   ↓
Monitor
```

------------------------------------------------------------------------

# 🏗️ Infrastructure as Code

## Terraform

Typical workflow:

``` bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
```

Concepts:

-   Provider
-   Resource
-   Data Source
-   Variable
-   Output
-   Local
-   Module
-   State
-   Backend
-   Workspace
-   Dependency
-   `count`
-   `for_each`
-   Dynamic Blocks

Example structure:

``` text
terraform-aws-project/
├── modules/
│   ├── vpc/
│   ├── security-group/
│   ├── ec2/
│   └── rds/
│
└── environments/
    ├── dev/
    └── prod/
```

------------------------------------------------------------------------

# 🖥️ AWS CLI

``` bash
aws configure
aws sts get-caller-identity
aws s3 ls
aws s3 cp file.txt s3://my-bucket/
aws s3 sync ./website s3://my-bucket/
aws ec2 describe-instances
aws ec2 start-instances --instance-ids i-xxxxxxxx
aws ec2 stop-instances --instance-ids i-xxxxxxxx
aws lambda list-functions
aws logs describe-log-groups
```

------------------------------------------------------------------------

# 🏛️ Common Architecture Patterns

## 3-Tier Application

``` text
Route 53
   ↓
ALB
   ↓
EC2 / ECS
   ↓
RDS
```

Supporting services:

-   VPC
-   Auto Scaling
-   CloudWatch
-   IAM

## Highly Available Application

``` text
                 Route 53
                    ↓
                   ALB
              ┌─────┴─────┐
              ↓           ↓
             AZ-A        AZ-B
              ↓           ↓
             EC2         EC2
              └─────┬─────┘
                    ↓
                   RDS
```

## Serverless

``` text
User
 ↓
API Gateway
 ↓
Lambda
 ↓
DynamoDB
```

------------------------------------------------------------------------

# 🔧 Troubleshooting

## EC2 Cannot Be Accessed

Check:

1.  Instance state
2.  Security Group
3.  NACL
4.  Route Table
5.  Internet Gateway
6.  Public IP / Elastic IP
7.  OS firewall
8.  SSH/RDP service
9.  Key pair
10. SSM access

## ALB Returns 502/503

Check:

-   Target health
-   Target port
-   Security Groups
-   Health check path
-   Application process
-   Listener rules
-   Target group
-   Application logs

## Private EC2 Cannot Reach Internet

Verify:

``` text
Private EC2
   ↓
Private Route Table
   ↓
NAT Gateway
   ↓
Internet Gateway
   ↓
Internet
```

Also check:

-   NAT Gateway
-   Routes
-   NACL
-   Security Groups
-   DNS

## Lambda Timeout

Check:

-   Function timeout
-   VPC networking
-   NAT requirement
-   Security Groups
-   Downstream latency
-   DNS
-   External API connectivity
-   CloudWatch logs

## AccessDenied

Check:

1.  IAM identity policy
2.  Resource policy
3.  Explicit deny
4.  SCP
5.  Permission boundary
6.  Session policy
7.  KMS key policy where applicable

------------------------------------------------------------------------

# 🎯 Scenario-Based Interview Questions

## 1. Private EC2 Needs Internet

Use:

``` text
Private EC2
 ↓
NAT Gateway
 ↓
Internet Gateway
 ↓
Internet
```

------------------------------------------------------------------------

## 2. Application Must Survive AZ Failure

Use:

-   Multiple AZs
-   ALB
-   Auto Scaling
-   Multi-AZ database configuration where appropriate
-   Health checks
-   Monitoring

------------------------------------------------------------------------

## 3. Reduce Database Read Load

Use:

-   Read replicas
-   ElastiCache
-   Application caching
-   Query optimization
-   Indexing

------------------------------------------------------------------------

## 4. Process Large Asynchronous Workloads

``` text
Application
 ↓
SQS
 ↓
Workers / Lambda
 ↓
Database
```

Benefits:

-   Decoupling
-   Buffering
-   Retry handling
-   Independent scaling

------------------------------------------------------------------------

## 5. Serverless Registration Application

``` text
Frontend
 ↓
API Gateway
 ↓
Lambda
 ↓
DynamoDB
```

Add authentication, monitoring, logging, encryption, and appropriate
web/API protection.

------------------------------------------------------------------------

## 6. Zero/Low-Downtime Deployment

Choose among:

-   Rolling deployment
-   Blue/green deployment
-   Canary deployment

Consider:

-   Risk
-   Rollback
-   Traffic patterns
-   Application architecture
-   Operational complexity

------------------------------------------------------------------------

# 🧠 Interview Comparisons

  -----------------------------------------------------------------------
  Topic                               Key Difference
  ----------------------------------- -----------------------------------
  SG vs NACL                          Stateful resource firewall vs
                                      stateless subnet firewall

  ALB vs NLB                          L7 application routing vs L4
                                      network load balancing

  S3 vs EBS                           Object vs block storage

  EBS vs EFS                          Block vs shared file storage

  RDS Multi-AZ vs Read Replica        HA/failover vs read scaling

  SQS vs SNS                          Queue vs pub/sub

  ECS vs EKS                          AWS-native containers vs Kubernetes

  NAT Gateway vs IGW                  Private outbound access vs Internet
                                      connectivity

  VPC Peering vs TGW                  Point-to-point vs centralized
                                      connectivity

  IAM User vs Role                    Identity vs assumable temporary
                                      identity

  CloudWatch vs CloudTrail            Observability vs API auditing

  Secrets Manager vs Parameter Store  Secrets lifecycle vs
                                      parameter/configuration storage

  Lambda vs EC2                       Serverless execution vs virtual
                                      servers
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# ⚡ Rapid Revision

### Compute

``` text
EC2      → Virtual server
Lambda   → Serverless compute
ECS      → Containers
EKS      → Kubernetes
```

### Storage

``` text
S3       → Object
EBS      → Block
EFS      → File
FSx      → Specialized managed file systems
```

### Networking

``` text
VPC      → Network
Subnet   → Network segment
IGW      → Internet connectivity
NAT      → Private outbound Internet
ALB      → L7 load balancing
NLB      → L4 load balancing
Route 53 → DNS
TGW      → Network hub
```

### Databases

``` text
RDS        → Relational
DynamoDB   → NoSQL
ElastiCache → Cache
```

### Messaging

``` text
SQS         → Queue
SNS         → Pub/Sub
EventBridge → Events
```

### Security

``` text
IAM        → Access control
KMS        → Encryption keys
WAF        → Web protection
GuardDuty  → Threat detection
CloudTrail → API audit
Config     → Configuration compliance
```

------------------------------------------------------------------------

# 🧪 Hands-On Projects

## Project 1 --- EC2 Auto Scheduler

Services:

-   EC2
-   EventBridge Scheduler
-   Lambda
-   IAM
-   CloudWatch

Goal: automate start/stop schedules for non-production EC2 workloads.

## Project 2 --- Highly Available 3-Tier Application

Services:

-   VPC
-   ALB
-   EC2
-   Auto Scaling
-   RDS
-   Route 53
-   CloudWatch
-   Terraform

## Project 3 --- Serverless Registration Application

Services:

-   API Gateway
-   Lambda
-   DynamoDB
-   IAM
-   CloudWatch
-   S3

## Project 4 --- Multi-VPC Networking

Services:

-   VPC
-   Transit Gateway
-   Route Tables
-   Security Groups
-   NACL
-   Terraform

## Project 5 --- Terraform CI/CD

``` text
GitHub
 ↓
GitHub Actions
 ↓
Terraform Format
 ↓
Terraform Validate
 ↓
Terraform Plan
 ↓
Approval
 ↓
Terraform Apply
```

------------------------------------------------------------------------

# 🎓 Top 25 Topics to Master

1.  IAM
2.  VPC
3.  CIDR
4.  Subnets
5.  Route Tables
6.  Internet Gateway
7.  NAT Gateway
8.  Security Groups
9.  NACL
10. VPC Endpoints
11. EC2
12. AMI
13. EBS
14. ALB
15. Auto Scaling
16. Route 53
17. S3
18. RDS
19. Lambda
20. API Gateway
21. CloudWatch
22. CloudTrail
23. SQS / SNS / EventBridge
24. Terraform
25. CI/CD

------------------------------------------------------------------------

# 🏆 Cloud DevOps Interview Focus

Prioritize:

``` text
AWS
 │
 ├── Networking
 │    └── VPC / Subnets / Routing / TGW
 │
 ├── Security
 │    └── IAM / KMS / WAF
 │
 ├── Compute
 │    └── EC2 / ASG / ALB
 │
 ├── Serverless
 │    └── Lambda / API Gateway
 │
 ├── Storage & DB
 │    └── S3 / EBS / RDS / DynamoDB
 │
 ├── Automation
 │    └── Terraform
 │
 ├── CI/CD
 │    └── GitHub Actions / AWS tools
 │
 └── Operations
      └── CloudWatch / CloudTrail / Troubleshooting
```

------------------------------------------------------------------------

# 📖 Recommended Learning Order

## Beginner

``` text
AWS Fundamentals
↓
Regions / AZs
↓
IAM
↓
VPC
↓
EC2
↓
S3
```

## Intermediate

``` text
ALB
↓
Auto Scaling
↓
RDS
↓
Route 53
↓
CloudWatch
↓
CloudTrail
↓
Lambda
↓
API Gateway
```

## Advanced

``` text
Transit Gateway
↓
VPC Endpoints
↓
EventBridge
↓
SQS / SNS
↓
ECS / EKS
↓
Security
↓
HA / DR
↓
Cost Optimization
↓
Terraform
↓
CI/CD
↓
Troubleshooting
↓
Architecture Design
```

------------------------------------------------------------------------

# 📝 Interview Answer Framework

For scenario questions:

``` text
1. Understand the requirement
2. Identify the problem
3. Select AWS services
4. Explain the architecture
5. Explain security
6. Explain scalability
7. Explain availability
8. Explain monitoring
9. Explain cost
10. Explain failure/recovery
11. Explain rollback
```

> Do not only name a service. Explain **why** you selected it.

------------------------------------------------------------------------

# ⭐ Golden Rules

-   Use least-privilege IAM.
-   Prefer IAM roles over long-lived credentials.
-   Deploy critical workloads across multiple AZs.
-   Keep databases private where appropriate.
-   Choose ALB/NLB based on traffic requirements.
-   Use Auto Scaling for variable workloads.
-   Use S3 for object storage.
-   Use CloudWatch for observability.
-   Use CloudTrail for API auditing.
-   Encrypt sensitive data.
-   Automate infrastructure with Terraform.
-   Protect Terraform state.
-   Use CI/CD for repeatable deployments.
-   Design for failure.
-   Monitor before troubleshooting.
-   Optimize cost continuously.

------------------------------------------------------------------------

# ✅ Final Interview Checklist

-   [ ] AWS Regions & AZs
-   [ ] IAM Users, Groups, Roles & Policies
-   [ ] VPC & CIDR
-   [ ] Public vs Private Subnets
-   [ ] Route Tables
-   [ ] Internet Gateway
-   [ ] NAT Gateway
-   [ ] Security Groups
-   [ ] NACL
-   [ ] VPC Endpoints
-   [ ] Transit Gateway
-   [ ] EC2
-   [ ] AMI
-   [ ] EBS
-   [ ] ALB / NLB
-   [ ] Auto Scaling
-   [ ] Route 53
-   [ ] S3
-   [ ] S3 Replication
-   [ ] RDS
-   [ ] Multi-AZ vs Read Replica
-   [ ] DynamoDB
-   [ ] Lambda
-   [ ] API Gateway
-   [ ] SQS
-   [ ] SNS
-   [ ] EventBridge
-   [ ] ECS / EKS
-   [ ] CloudWatch
-   [ ] CloudTrail
-   [ ] KMS
-   [ ] Secrets Manager
-   [ ] WAF
-   [ ] Backup & DR
-   [ ] Cost Optimization
-   [ ] Terraform
-   [ ] Git / GitHub
-   [ ] CI/CD
-   [ ] Troubleshooting
-   [ ] Architecture Design
-   [ ] Scenario-Based Questions

------------------------------------------------------------------------

## 🎯 Repository Goal

The objective is not to memorize AWS services.

The goal is to understand:

> **What problem does this service solve, why would I choose it, how
> does it integrate with other services, and how would I troubleshoot it
> in production?**

------------------------------------------------------------------------

**AWS + Cloud DevOps Interview Preparation \| GitHub Ready**
