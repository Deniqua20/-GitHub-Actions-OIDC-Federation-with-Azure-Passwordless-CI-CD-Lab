# -GitHub-Actions-OIDC-Federation-with-Azure-Passwordless-CI-CD-Lab

## Overview
This lab demonstrates how to eliminate long-lived credentials in 
CI/CD pipelines by replacing static secrets with short-lived tokens 
using OpenID Connect (OIDC) federation between GitHub Actions and 
Microsoft Azure. This is a modern Zero Trust approach to securing 
automated workflows.

---

## Objectives
- Configure OIDC trust between GitHub Actions and Azure
- Replace long-lived secrets with short-lived federated tokens
- Assign least-privilege roles to GitHub Actions workflows
- Validate secure access to Azure resources without stored credentials
- Monitor identity federation events in Azure

---

## Tools & Technologies
- GitHub Actions
- Microsoft Azure (Entra ID / App Registration)
- OpenID Connect (OIDC)
- Azure RBAC
- PowerShell / Azure CLI

---

## Lab Breakdown

### 1. Azure App Registration & Federated Credentials
- Created an App Registration in Azure Entra ID
- Configured federated identity credentials for GitHub Actions
- Scoped trust to a specific repository and branch
- Avoided storing any client secrets or passwords

### 2. GitHub Actions Workflow Configuration
- Configured workflow with OIDC token permissions
- Used azure/login action with federated credentials
- Verified short-lived token exchange at runtime

### 3. Least-Privilege Role Assignment
- Assigned minimum required Azure RBAC role to the App Registration
- Scoped access to specific resource group only
- Verified no standing access outside of workflow execution

### 4. Secrets Elimination
- Removed all long-lived credentials from GitHub Secrets
- Validated pipeline runs successfully using only OIDC tokens
- Documented before/after security posture

### 5. Monitoring & Audit
- Reviewed Azure Entra ID sign-in logs for federated authentications
- Verified token claims and audience validation
- Monitored for unauthorized federation attempts

---

## Key Takeaways
- OIDC federation eliminates credential sprawl in CI/CD pipelines
- Short-lived tokens reduce the blast radius of a compromised workflow
- Least-privilege RBAC scoping is critical even for automated identities



## Screenshots
*(Coming soon — configurations and workflow screenshots in progress)*

---

## References
- [GitHub OIDC with Azure](https://docs.github.com/en/actions/security-guides/configuring-openid-connect-in-azure)
- [Azure Federated Identity Credentials](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Azure Login GitHub Action](https://github.com/Azure/login)
