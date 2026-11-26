### Mavencrest AWS Multi-Account Landing Zone

The project provides a standardized way to provision and govern AWS accounts for new teams, departments, applications, and environments without manually rebuilding security, networking, policy, and access controls each time.

Real-world use cases:
- a new department like Finance, Engineering, or Data getting its own governed subscription set
- onboarding a new application team that needs separate dev, test, and prod subscriptions
- a newly acquired business unit that needs to be integrated into the company’s Azure governance model

## Platform and Workload Architecture
AWS multi-account landing zone designed to provide secure, scalable, and governed cloud environments using Infrastructure as Code.

It has a shared platform layer for management groups, policies, monitoring, security, and hub networking, plus a separate production workload repo for the prod spoke VPC, subnet, subnets, and hub-spoke peering. 

Terraform state is centrally stored in S3 with replication storage in Azure Storage. There are separate state files for the platform and workload environments. 

## Scope

- AWS Organizations and multi-account structure
- Organizational Units (OU) hierarchy
- Service Control Policies (SCPs) and governance guardrails
- Centralized logging and monitoring
- Security and workload account separation
- IAM and cross-account access
- Terraform-based Infrastructure as Code
- GitHub Actions with OIDC
- Workload account onboarding

