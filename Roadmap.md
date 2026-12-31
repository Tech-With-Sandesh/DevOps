# Complete DevOps Roadmap 2027

AI + DevOps Youtube playlist : https://youtube.com/playlist?list=PLIDhZ_VtRskjZSfaEUeNe_x3gWWl-xiwD&si=OanPa5gLr0ASjwKd

All DevOps Playlists : https://www.youtube.com/@TechWorldwithSandesh/playlists

A step-by-step path from zero to job-ready DevOps engineer: **10 steps in about 10 months**, studying 1-2 hours a day.

Each step tells you what to learn, what to build, and how to know you're ready to move on. If a step takes longer than a month, that's fine. **The order matters more than the speed.**

> ⭐ Star this repo to find it again, and fork it to tick off your own progress.

## Contents

- [The roadmap at a glance](#the-roadmap-at-a-glance)
- [How to use this roadmap](#how-to-use-this-roadmap)
- [Step 1: Linux, Networking and Git](#step-1-linux-networking-and-git)
- [Step 2: Bash and Python](#step-2-bash-and-python)
- [Step 3: AWS Basics](#step-3-aws-basics)
- [Step 4: Docker, CI/CD and Artifacts](#step-4-docker-cicd-and-artifacts)
- [Step 5: Advanced AWS](#step-5-advanced-aws)
- [Step 6: Terraform and Ansible](#step-6-terraform-and-ansible)
- [Step 7: Kubernetes](#step-7-kubernetes)
- [Step 8: Helm and GitOps](#step-8-helm-and-gitops)
- [Step 9: Observability and DevSecOps](#step-9-observability-and-devsecops)
- [Step 10: Projects and Job Preparation](#step-10-projects-and-job-preparation)
- [Using AI the right way](#using-ai-the-right-way)
- [Certifications](#certifications)
- [Common mistakes](#common-mistakes)
- [What to learn next](#what-to-learn-next)
- [Contributing](#contributing)

## The roadmap at a glance

```mermaid
flowchart TD
    A["1. Linux + Networking + Git"] --> B["2. Bash + Python"]
    B --> C["3. AWS Basics"]
    C --> D["4. Docker + CI/CD + Artifacts"]
    D --> E["5. Advanced AWS"]
    E --> F["6. Terraform + Ansible"]
    F --> G["7. Kubernetes"]
    G --> H["8. Helm + GitOps"]
    H --> I["9. Observability + DevSecOps"]
    I --> J["10. Projects + Jobs"]
```

| Month | Step | Main tools | What you'll build |
|:---:|---|---|---|
| 1 | Linux, Networking, Git | Ubuntu, SSH, Nginx, GitHub | A web server you set up by hand |
| 2 | Bash and Python | Bash, Python, cron | A backup and health-check script |
| 3 | AWS Basics | IAM, EC2, S3, VPC | A website in your own VPC |
| 4 | Docker, CI/CD, Artifacts | Docker, GitHub Actions, ECR | A pipeline that builds and pushes an image |
| 5 | Advanced AWS | ALB, Auto Scaling, RDS, Lambda, ECS | A highly available container app |
| 6 | Terraform and Ansible | Terraform, Ansible | Your AWS setup, rebuilt as code |
| 7 | Kubernetes | kubectl, kind, EKS | A multi-service app on a cluster |
| 8 | Helm and GitOps | Helm, Argo CD | Deployments driven by Git |
| 9 | Observability, DevSecOps | Prometheus, Grafana, Loki, Trivy | Dashboards, alerts and security scans |
| 10 | Projects and Jobs | Everything above | Three portfolio projects |

## How to use this roadmap

1. **Go in order.** Each step uses skills from the one before it.
2. **Build more than you watch.** Aim for about 30% learning and 70% hands-on practice.
3. **Put everything on GitHub.** Your commits become proof of your skills.
4. **Write down what breaks.** Your troubleshooting notes will become your interview stories.
5. **Move on at "good enough".** Pass the "Ready to move on" check, then keep going.

> [!WARNING]
> **Protect yourself from surprise cloud bills.** Before you create anything in AWS, turn on MFA for the root user, set up an AWS Budgets alert, and check the current free tier terms. Load balancers, NAT gateways, RDS databases and EKS clusters can cost money even when idle. Delete them when you finish each lab.

---

## Step 1: Linux, Networking and Git

**Why it matters:** Most servers and containers run Linux, and many production issues turn out to be network issues.

**Linux**

- [ ] Files and navigation: `ls`, `cd`, `cp`, `mv`, `find`
- [ ] Permissions and users: `chmod`, `chown`, `sudo`
- [ ] Processes and services: `ps`, `top`, `kill`, `systemctl`
- [ ] Logs and text: `journalctl`, `tail -f`, `grep`, `awk`, `sed`
- [ ] Disk and memory: `df -h`, `du -sh`, `free -h`
- [ ] SSH keys and package management

**Networking**

- [ ] IP addresses, subnets and CIDR
- [ ] TCP vs UDP, and common ports (22, 53, 80, 443)
- [ ] DNS, HTTP and HTTPS/TLS
- [ ] Firewalls, NAT, reverse proxies and load balancers
- [ ] Debugging: `ping`, `curl`, `dig`, `ss`, `traceroute`

**Git**

- [ ] `clone`, `add`, `commit`, `push`, `pull`
- [ ] Branches, merges, rebases and conflicts
- [ ] Pull requests and code reviews
- [ ] Undoing mistakes: `restore`, `revert`, `reset`, `reflog`

**Build this:** Set up an Ubuntu virtual machine, connect with an SSH key, install Nginx, and serve a simple web page. Push the page and your setup notes to GitHub.

**Ready to move on when you can:**

- Explain what happens when you type a URL and press Enter
- Find out why a service isn't starting by reading its logs
- Resolve a merge conflict without panicking

**Resources:** [Linux Journey](https://labex.io/linuxjourney) · [Pro Git book](https://git-scm.com/book/en/v2) · [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)

---

## Step 2: Bash and Python

**Why it matters:** DevOps is about automating repeated work. You don't need to be a software developer, but you do need to read and write scripts.

**Bash**

- [ ] Variables, conditions, loops and functions
- [ ] Exit codes, pipes and redirection
- [ ] Safer scripts with `set -euo pipefail`
- [ ] Scheduling with cron

**Python**

- [ ] Data types, functions, modules and virtual environments
- [ ] Reading and writing files
- [ ] Error handling and logging
- [ ] Calling REST APIs with `requests`
- [ ] Automating AWS with `boto3` (come back to this after Step 3)

**Data formats**

- [ ] YAML, which you'll use in almost every later step
- [ ] JSON, and filtering it with `jq`

**Build this:** Write a Bash script that backs up a folder and deletes backups older than 7 days. Then write a Python script that checks a list of websites and reports any that are down.

**Ready to move on when you can:**

- Automate a small task without copying a full solution
- Read someone else's script and explain what it does

**Resources:** [Bash manual](https://www.gnu.org/software/bash/manual/bash.html) · [ShellCheck](https://www.shellcheck.net/) · [Official Python tutorial](https://docs.python.org/3/tutorial/) · [Automate the Boring Stuff](https://automatetheboringstuff.com/)

---

## Step 3: AWS Basics

**Why it matters:** Learn one cloud well and the concepts carry over to the others. This roadmap uses AWS, but Azure or Google Cloud works too if it's more common where you want to work.

- [ ] **Core ideas:** regions, Availability Zones, shared responsibility model
- [ ] **IAM:** users, groups, roles, policies, least privilege
- [ ] **EC2:** instances, AMIs, security groups, EBS volumes
- [ ] **S3:** buckets, versioning, lifecycle rules, bucket policies
- [ ] **VPC:** public and private subnets, route tables, internet and NAT gateways
- [ ] **CloudWatch:** basic metrics, logs and alarms
- [ ] **AWS CLI:** set up access and manage resources from the terminal

**Build this:** Create a VPC with public and private subnets. Launch an EC2 instance in the public subnet, install Nginx, and load a file from S3 using an IAM role instead of access keys.

**Ready to move on when you can:**

- Explain the difference between a public and a private subnet
- Explain why an IAM role is safer than access keys stored on a server
- Work out why you can't connect to an EC2 instance

**Resources:** [AWS documentation](https://docs.aws.amazon.com/) · [AWS Skill Builder](https://skillbuilder.aws/) · [AWS Free Tier](https://aws.amazon.com/free/)

---

## Step 4: Docker, CI/CD and Artifacts

**Why it matters:** This is the heart of DevOps. You build your app once, store that exact version, and deploy the same version everywhere.

**Docker**

- [ ] Images, containers and layers
- [ ] Writing a Dockerfile
- [ ] Volumes, networks and environment variables
- [ ] Docker Compose for multi-container apps
- [ ] Smaller, safer images: multi-stage builds, non-root users, `.dockerignore`

**CI/CD with GitHub Actions**

- [ ] Workflows, jobs, steps and runners
- [ ] Building and testing on every pull request
- [ ] Secrets, environments and approvals
- [ ] Connecting to AWS with OIDC instead of long-lived keys
- [ ] Deployment strategies: rolling, blue-green and canary

**Artifact management**

- [ ] What an artifact is: a container image, package or binary made by your build
- [ ] Container registries: Amazon ECR, Docker Hub, GitHub Container Registry
- [ ] Universal repositories: Sonatype Nexus, JFrog Artifactory
- [ ] Versioning with semantic versions or commit SHAs, and why `latest` is risky
- [ ] Retention rules that remove old artifacts

```mermaid
flowchart LR
    A[Push code] --> B[Test] --> C[Build image] --> D[Scan] --> E[Push to registry] --> F[Deploy]
```

> **Also worth knowing:** Jenkins and GitLab CI are still widely used. Learn GitHub Actions first, and the ideas will transfer.

**Build this:** Containerize a small web app. Create a pipeline that tests it, builds an image, tags it with the commit SHA, and pushes it to ECR.

**Ready to move on when you can:**

- Explain the difference between an image and a container
- Fix a failed pipeline by reading its logs
- Trace a running container back to the commit that built it

**Resources:** [Docker docs](https://docs.docker.com/learn/) · [GitHub Actions docs](https://docs.github.com/en/actions) · [Amazon ECR docs](https://docs.aws.amazon.com/ecr/)

---

## Step 5: Advanced AWS

**Why it matters:** One EC2 instance is a demo. Production systems have to handle traffic spikes and survive failures.

| Area | Services | What to understand |
|---|---|---|
| Traffic | ALB, Route 53, CloudFront, ACM | Routing, DNS, caching, HTTPS |
| Scaling | Auto Scaling groups, launch templates | Health checks, scaling policies |
| Databases | RDS, Aurora, DynamoDB | Multi-AZ, read replicas, backups |
| Containers | ECS, Fargate | Tasks, services, deployments |
| Serverless | Lambda, API Gateway, EventBridge | Triggers, limits, cold starts |
| Messaging | SQS, SNS | Decoupling, retries, dead-letter queues |
| Secrets | Secrets Manager, Parameter Store, KMS | Encryption, rotation |
| Operations | CloudWatch, CloudTrail | Alarms, audit logs |

- [ ] Design across multiple Availability Zones
- [ ] Understand backups, RPO and RTO
- [ ] Learn the basics of the AWS Well-Architected Framework
- [ ] Practise cost control (FinOps): tagging, right-sizing, budgets, Spot and Savings Plans

**Build this:** Deploy your container from Step 4 to ECS Fargate behind an Application Load Balancer, with an RDS database in private subnets. Store the database password in Secrets Manager.

**Ready to move on when you can:**

- Draw a highly available three-tier architecture from memory
- Explain when you'd choose EC2, ECS or Lambda
- Name the biggest costs in your design

**Resources:** [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/) · [AWS Architecture Center](https://aws.amazon.com/architecture/) · [Amazon ECS docs](https://docs.aws.amazon.com/ecs/)

---

## Step 6: Terraform and Ansible

**Why it matters:** Clicking through a console is slow and hard to repeat. Code can be reviewed, reused and rebuilt.

**Simple rule:** Terraform *creates* infrastructure. Ansible *configures* what runs on it.

**Terraform**

- [ ] Providers, resources, variables, outputs and data sources
- [ ] The workflow: `init`, `plan`, `apply`, `destroy`
- [ ] State, remote state in S3, and state locking
- [ ] Modules, `for_each` and separate environments
- [ ] Importing existing resources and detecting drift
- [ ] Running `plan` on pull requests

**Ansible**

- [ ] Inventory, playbooks, tasks and handlers
- [ ] Roles, variables and templates
- [ ] Idempotency: running it twice is safe
- [ ] Ansible Vault for secrets

> [!CAUTION]
> Never commit Terraform state files or secrets to Git. State can contain passwords in plain text.

> **Also worth knowing:** OpenTofu is an open-source fork of Terraform with a very similar workflow.

**Build this:** Destroy your Step 5 setup and rebuild it with Terraform. Then use Ansible to install and configure Nginx on two EC2 instances.

**Ready to move on when you can:**

- Rebuild your whole environment with one command
- Explain what Terraform state is and what happens if you lose it
- Read a `plan` and spot a dangerous change

**Resources:** [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials) · [Ansible docs](https://docs.ansible.com/) · [OpenTofu docs](https://opentofu.org/docs/)

---

## Step 7: Kubernetes

**Why it matters:** Kubernetes runs containers at scale. It's much easier now that you understand Linux, networking, containers and cloud.

- [ ] **Architecture:** API server, etcd, scheduler, controllers, kubelet
- [ ] **Workloads:** Pods, Deployments, StatefulSets, DaemonSets, Jobs
- [ ] **Networking:** Services, DNS, Ingress, Gateway API, NetworkPolicies
- [ ] **Configuration:** ConfigMaps, Secrets, namespaces
- [ ] **Storage:** PersistentVolumes, PersistentVolumeClaims, StorageClasses
- [ ] **Reliability:** liveness, readiness and startup probes, plus requests and limits
- [ ] **Scaling:** Horizontal Pod Autoscaler and node autoscaling
- [ ] **Security:** RBAC, service accounts, Pod Security Standards
- [ ] **Managed Kubernetes:** Amazon EKS

**Your first troubleshooting commands**

```bash
kubectl get pods -A
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl exec -it <pod-name> -- sh
```

| Problem | Check first |
|---|---|
| `CrashLoopBackOff` | Previous logs, configuration, liveness probe |
| `ImagePullBackOff` | Image name, tag, registry access |
| `Pending` | Node resources, taints, storage |
| `OOMKilled` | Memory limit and memory usage |
| Service not reachable | Labels, endpoints, ports, NetworkPolicies |

**Build this:** Run a local cluster with kind or minikube. Deploy a frontend, an API and a database with probes, resource limits and persistent storage. Then break it on purpose and fix it.

**Ready to move on when you can:**

- Explain the path from a user's request to a Pod
- Debug the five problems above without a guide
- Do a rolling update and roll it back

**Resources:** [Kubernetes docs](https://kubernetes.io/docs/home/) · [kind](https://kind.sigs.k8s.io/) · [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) (optional, for a deeper look)

---

## Step 8: Helm and GitOps

**Why it matters:** Helm packages your Kubernetes files so you can reuse them. GitOps makes Git the source of truth for what runs in your cluster.

**Helm**

- [ ] Charts, templates, values and releases
- [ ] `helm install`, `upgrade`, `rollback`, `template`, `lint`
- [ ] Separate values files for dev, staging and production
- [ ] Storing charts in an OCI registry such as ECR
- [ ] Kustomize, a template-free alternative

**GitOps with Argo CD**

- [ ] The four principles: declarative, versioned, pulled automatically, continuously reconciled
- [ ] Applications, sync policies, self-healing and pruning
- [ ] Separate repositories for app code and deployment configuration
- [ ] Promoting changes between environments with pull requests
- [ ] Handling secrets with External Secrets Operator or Sealed Secrets
- [ ] Rolling back by reverting a commit

```mermaid
flowchart LR
    A[Code change] --> B[CI builds image] --> C[Update config repo] --> D[Argo CD detects change] --> E[Cluster syncs]
```

> **Also worth knowing:** Flux is the other major GitOps tool. The ideas are the same.

**Build this:** Turn your Step 7 app into a Helm chart and deploy it with Argo CD. Manually change something in the cluster and watch Argo CD put it back.

**Ready to move on when you can:**

- Deploy to two environments from the same chart
- Explain push-based vs pull-based deployment
- Roll back a bad release using only Git

**Resources:** [Helm docs](https://helm.sh/docs/) · [Argo CD docs](https://argo-cd.readthedocs.io/en/stable/) · [OpenGitOps](https://opengitops.dev/)

---

## Step 9: Observability and DevSecOps

**Why it matters:** You need to find problems before your users do, and catch security issues before they reach production.

**Observability**

- [ ] The three signals: metrics, logs and traces
- [ ] **Prometheus:** exporters, PromQL and alert rules
- [ ] **Grafana:** useful dashboards, not just pretty ones
- [ ] **Loki** or the **ELK Stack:** centralized logs
- [ ] **OpenTelemetry:** collecting traces and other telemetry
- [ ] **Alertmanager:** routing alerts and avoiding alert fatigue
- [ ] The four golden signals: latency, traffic, errors and saturation

**Reliability**

- [ ] SLIs, SLOs and error budgets
- [ ] Incident response, runbooks and blameless postmortems

**DevSecOps**

| Check | Example tools |
|---|---|
| Leaked secrets | Gitleaks |
| Code quality and security | SonarQube, Semgrep, CodeQL |
| Vulnerable dependencies | Dependabot, Trivy |
| Container images | Trivy, Grype |
| Infrastructure as code | Checkov, Trivy |
| Cluster policies | Kyverno, OPA Gatekeeper |

- [ ] Add these checks to your pipeline
- [ ] Pin third-party GitHub Actions to a full commit SHA
- [ ] Learn the basics of SBOMs and image signing with Cosign

**Build this:** Add Prometheus, Grafana and Loki to your cluster. Create a dashboard for the four golden signals and one alert for high error rates. Then make your pipeline fail when an image has a critical vulnerability.

**Ready to move on when you can:**

- Use metrics and logs together to find the cause of a problem
- Define a sensible SLO for your app
- Explain what your pipeline blocks, and why

**Resources:** [Prometheus docs](https://prometheus.io/docs/introduction/overview/) · [Grafana docs](https://grafana.com/docs/) · [OpenTelemetry docs](https://opentelemetry.io/docs/) · [Google SRE books](https://sre.google/books/) · [Trivy docs](https://trivy.dev/)

---

## Step 10: Projects and Job Preparation

**Why it matters:** Projects show employers what you can do. Three complete, well-documented projects beat ten copied tutorials.

### Project 1: Static website with CI/CD (beginner)

Host a website on S3 and CloudFront, with every push deployed by GitHub Actions.

- [ ] Private S3 bucket behind CloudFront with HTTPS
- [ ] AWS access through OIDC, with no stored keys
- [ ] Automatic cache invalidation

### Project 2: Production-style container app (intermediate)

Run a containerized app on ECS Fargate, with everything built in Terraform.

- [ ] Load balancer, auto scaling and RDS across multiple Availability Zones
- [ ] Reusable Terraform modules and remote state
- [ ] Image scanning and alarms

### Project 3: GitOps platform on Kubernetes (advanced)

Deploy a microservices app to Kubernetes with full GitOps and monitoring.

- [ ] Helm charts delivered by Argo CD
- [ ] Prometheus, Grafana and Loki
- [ ] Security checks in the pipeline and policies in the cluster
- [ ] A written postmortem of a failure you caused on purpose

### Every project README should include

- [ ] What it does and the problem it solves
- [ ] An architecture diagram
- [ ] Steps to run it and to **clean it up**
- [ ] Decisions you made and their trade-offs
- [ ] Problems you hit and how you fixed them
- [ ] Estimated running cost

### Interview preparation

- [ ] Prepare a two-minute walkthrough of each project
- [ ] Practise scenario questions out loud
- [ ] Prepare stories about a failure, a fix and an improvement
- [ ] Start applying before you feel 100% ready

**Practice questions**

1. A Pod is in `CrashLoopBackOff`. What do you do?
2. A website is slow, but the CPU usage is normal. Where do you look?
3. A deployment broke production. Walk me through your next 15 minutes.
4. Two people run `terraform apply` at the same time. What happens?
5. Your AWS bill doubled this month. How do you investigate?
6. How would you deploy with no downtime?
7. An access key was pushed to a public repo. What do you do first?

---

## Using AI the right way

AI tools can speed up your learning, but they won't replace the basics.

**Good uses**

- Explaining errors and unfamiliar configuration
- Drafting scripts, Dockerfiles and Terraform that you then review
- Quizzing you before an interview

**Rules to follow**

- Never run a command you can't explain
- Never paste passwords, keys or private company data into an AI tool
- Always review the `plan` or diff before applying AI-generated changes
- Try to solve a problem yourself first, since that's how you learn to troubleshoot

## Certifications

Certifications are optional. They can help you get noticed, but they work best alongside projects.

| When | Certification |
|---|---|
| After Step 3 | AWS Certified Cloud Practitioner (optional, for complete beginners) |
| After Step 5 | AWS Certified Solutions Architect - Associate |
| After Step 6 | HashiCorp Certified: Terraform Associate |
| After Step 8 | Certified Kubernetes Administrator (CKA) |
| With work experience | AWS Certified DevOps Engineer - Professional |

If you only do one or two, start with **Solutions Architect - Associate** and **CKA**. Check the official pages for current exam versions and prices.

## Common mistakes

- **Starting with Kubernetes.** Without Linux, networking and containers, it feels impossible.
- **Learning three clouds at once.** Go deep on one first.
- **Watching tutorials without building.** You learn most when things break.
- **Collecting tools.** Employers want problem solvers, not a long list of logos.
- **Ignoring networking.** It comes up everywhere, especially in troubleshooting.
- **Leaving cloud resources running.** Clean up after every lab.
- **Waiting to feel ready.** Start applying while you're building your projects.

## What to learn next

Once you're working in DevOps, choose a direction:

- **Platform Engineering:** Backstage, Crossplane, internal developer platforms
- **Site Reliability Engineering:** advanced SLOs, chaos engineering, capacity planning
- **Cloud Security:** threat modelling, compliance, policy as code
- **MLOps:** model pipelines, model serving, GPU workloads
- **Service mesh and advanced networking:** Istio, Linkerd, Cilium and eBPF

## Contributing

Found a mistake, a broken link or a great free resource? Open an issue or send a pull request.

---

**If this helped you, give it a ⭐ and share it with a friend who keeps saying "I'll start tomorrow."**
