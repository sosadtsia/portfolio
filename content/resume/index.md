---
title: "Resume"
---

# Sviatoslav Osadtsia (Slav)

Waterloo, ON | [sviatoslav.osadtsia@gmail.com](mailto:sviatoslav.osadtsia@gmail.com) | [LinkedIn](https://www.linkedin.com/in/sviatoslavosadtsia/)

&nbsp;

## Professional Summary

DevOps developer applying SRE principles to deliver reliable, scalable systems. Skilled in infrastructure automation, proactive monitoring, incident management, containerization, and workflow automation. Collaborative, customer-focused, passionate about automation and knowledge sharing.

## Work Experience

### DevOps Developer

**Skillsoft** | 09/2019 - Present

- Achitected an independent Terraform service deployment workflow using GitHub Actions and AWS CodeBuild runners standardize standalone infrastructure (e.g., AWS DevOps agent) with minimal cross-service dependencies.
- Architected and deployed a new admin pipeline across multiple AWS regions to setup Github Actions runners for independet service delivery.
- Built a custom CodeBuild image with Chainguard to use by GitHub Actions runners, removing per-job tool installs so builds start from a maintained image.
- Moved infrastructure and platform deployments onto AWS APIs, using Terraform for infrastructure and Systems Manager for platform delivery.
- Built a us-west-2 disaster-recovery environment from the existing production definition so the region can be rebuilt from master.
- Automated AMI images and related snapshots cleanup using Python and the AWS SDK on a weekly GitHub Actions schedule, enforcing a 12-month retention policy across multiple accounts and regions to save $3,000/month ($36K/year) in EC2 service costs.
- Automated pull request creation for dependency updates across GitHub repositories using Terraform, GitHub Actions and Renovate. Integrated Jira to auto-create issues assigned to code owners, improving visibility and accountability in the development workflow.
- Automated monitoring of detached EBS volumes using AWS Lambda, Python, sending email alerts via AWS SES to proactively notify stakeholders and support cloud cost optimization.
- Created GitHub Actions for workflow monitoring with OpsGenie alerting, including tailored on-call schedules to route incidents based on team members geographic locations, ensuring effective off-hours coverage.
- Reduced security vulnerabilities by 35% by automating CIS checks with Ansible and kube-bench.
- Automated container image synchronization from Docker Hub to a private registry using AWS CodeBuild and Dregsy, reducing reliance on public pulls and mitigating rate-limit issues by 90%. Reduced deployment times by 35% through process improvement and automation.
- Automated backup processes using AWS Backup and Terraform, cutting data recovery time by 50% compared to the previous self-hosted solution.
- Improved deployment reliability and speed by automating releases with GitHub Actions and Packages, reducing manual steps by 85% and boosting release throughput by 50%.

### Lead Backup Engineer Analyst

**Skillsoft** | 05/2014 - 09/2019

- Designed and executed a disaster recovery plan, achieving RPO of 15 minutes and RTO of 30 minutes.
- Migrated on-premises infrastructure to AWS, reducing hosting costs by 30% and improving system scalability.
- Reduced disaster recovery time from 30 hours to 3 hours, enabling faster recovery and minimal service disruption during critical events.
- Saved $60,000 annually by optimizing software and hardware maintenance through vendor negotiations and streamlined management practices.

### System Administrator

**McCain Foods** | 02/2009 - 04/2014

- Raised the backup success rate from 60% to 98% with Commvault and IBM storage arrays.
- Moved 2 petabytes from EMC arrays to IBM arrays without data loss.

### System Administrator

**SCHEDRO** | 09/2004 - 01/2009

- Operated private cloud infrastructure for more than 1,000 users.

## Skills

- Infrastructure as code: Terraform, CloudFormation, Crossplane
- Configuration management: Ansible
- Cloud: Amazon Web Services
- Containers: Docker, Kubernetes, Helm, Kustomize
- Delivery: GitHub Actions, Argo CD, AWS CodeStar
- Delivery methods: Scrum, Kanban
- Monitoring: OpsGenie, Amazon CloudWatch, Zabbix, New Relic
- Scripting: Bash, Python

## Certifications

- AWS Certified Solutions Architect – Professional
- AWS Certified DevOps Engineer – Professional
- HashiCorp Certified: Terraform Associate

## Education

Master of Science in Electromechanical Engineering

**Lviv Polytechnic National University** | 2003

## Languages

- English, fluent
- Ukrainian, fluent
- Russian, fluent

## Additional Information

- Canadian citizen

## Downloads

- [PDF](resume.pdf)
- [Plain text](resume.txt)
