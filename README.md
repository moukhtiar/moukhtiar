# Muktar Mohamed

**Cloud & DevOps Engineer, based in the UAE**

I build Azure infrastructure with code and ship it through CI/CD pipelines, with security, networking and identity designed in from the start.

## Featured Projects

**[Private Web App behind Application Gateway WAF](https://github.com/moukhtiar/azure-appgw-waf-private-webapp)**
A web app with public access disabled, published only through Application Gateway with WAF. It uses a private endpoint and private DNS, VNet integration, and Log Analytics for access and firewall logs. Built with OpenTofu and deployed by GitHub Actions using OIDC, with an approval gate before apply.

![Architecture](https://raw.githubusercontent.com/moukhtiar/azure-appgw-waf-private-webapp/main/appgw-waf-webapp-topology.png)

**[Remote State and a Plan on Every Pull Request](https://github.com/moukhtiar/devops-102-remote-state)**
A practice project using OpenTofu, GitHub and Azure Pipelines. State is kept in Azure Storage with Entra ID authentication, and the pipeline signs in with workload identity federation, so there's no client secret. Each pull request to `main` gets a format check, validate and plan before it can merge. It plans only and doesn't apply.

## What I work with

- **Infrastructure as code:** Terraform, OpenTofu, Bicep
- **CI/CD:** Azure Pipelines, GitHub Actions, OIDC sign-in to Azure, approval gates
- **Azure:** hub-spoke networking, private endpoints, Application Gateway and WAF
- **Scripting and tools:** PowerShell, Bash, Linux, Git
- **Security and monitoring:** Microsoft Defender, Sentinel, Log Analytics, identity and access

## Certifications

- AZ-305, AZ-104, AZ-500, SC-200, SC-300
- Fortinet NSE 4 (FortiOS 7.6)
- CISSP (in progress)

## Contact

[LinkedIn](https://www.linkedin.com/in/muktar-mo/)
