<p align="center">
  <img src="./banner.svg" alt="Muktar Mohamed, Cloud &amp; DevOps Engineer" width="100%">
</p>

<p align="center">
  <strong>Cloud &amp; Security Engineer </strong> · Azure · OpenTofu · Zero Trust · DevSecOps<br>
  I build secure Azure infrastructure as code and ship it through keyless CI/CD pipelines,<br>
  with security, networking, and identity designed in from the start.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/muktar-mo/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
</p>

## Toolbox

<p align="center">
  <img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge" alt="Azure">
  <img src="https://img.shields.io/badge/OpenTofu-FFDA18?style=for-the-badge&logo=opentofu&logoColor=black" alt="OpenTofu">
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Bicep-1E88E5?style=for-the-badge" alt="Bicep">
  <img src="https://img.shields.io/badge/Azure_Pipelines-2560E0?style=for-the-badge" alt="Azure Pipelines">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge" alt="PowerShell">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</p>

| Area | What I build and operate |
|---|---|
| **Delivery & IaC** | Keyless CI/CD pipelines (OIDC / Workload Identity Federation), PR validation gates, approval flows |
| **Networking** | Hub-spoke topologies, private endpoints, Application Gateway with WAF, private DNS |
| **Identity & Governance** | Microsoft Entra ID (PIM, Conditional Access, least-privilege RBAC), Microsoft Purview |
| **Detection & Response** | Microsoft Defender for Cloud, Microsoft Sentinel (KQL rules, Logic Apps playbooks), Log Analytics |

## Featured Projects

### [Private Web App behind Application Gateway WAF](https://github.com/moukhtiar/azure-appgw-waf-private-webapp)

`OpenTofu` `GitHub Actions` `Application Gateway` `WAF` `Private Endpoint`

A private Azure Web App with public access disabled, exposed solely through Application Gateway with WAF. GitHub Actions deploys the infrastructure using keyless OIDC authentication and an environment approval gate before apply.

* **Security controls:** Public access disabled, private DNS, VNet integration, and least-privilege RBAC.
* **Observability:** Access and WAF firewall logs routed directly to Log Analytics.
* **Roadmap:** Migrating frontend listeners to HTTPS 443 with Key Vault-managed certificates and tuning WAF DRS 2.1 rules before enabling Prevention mode.

<p align="center">
  <img src="https://raw.githubusercontent.com/moukhtiar/azure-appgw-waf-private-webapp/main/appgw-waf-webapp-topology.png" alt="Architecture of the private web app behind Application Gateway" width="700"><br>
  <sub><em>Architecture: private Web App isolated behind Application Gateway WAF and private endpoints</em></sub>
</p>

### [Remote State and a Plan on Every Pull Request](https://github.com/moukhtiar/devops-102-remote-state)

`OpenTofu` `Azure Pipelines` `Azure Storage` `Workload Identity Federation`

Remote state governance with automated pull-request validation. State is stored in Azure Storage with Microsoft Entra ID authentication (shared keys disabled), and the pipeline authenticates without client secrets.

* **PR guardrails:** Every pull request to `main` runs `fmt`, `validate`, and `plan` checks before merge—planning only, never applying.
* **Verification:** Includes negative security test evidence confirming branch policies block unvalidated or improperly formatted changes.

<p align="center">
  <img src="https://raw.githubusercontent.com/moukhtiar/devops-102-remote-state/main/evidence/102-pr-plan-diff.png" alt="OpenTofu plan running in Azure Pipelines for a pull request" width="500"><br>
  <sub><em>Pipeline evidence: automated OpenTofu plan diff triggered on a pull request</em></sub>
</p>

### [Microsoft Sentinel SOC Automation Playbooks](https://github.com/moukhtiar/soc-automation-playbooks)

`Microsoft Sentinel` `Logic Apps` `SOAR` `Incident Response`

Automated incident enrichment and notification workflow built for Microsoft Sentinel.

* **Automation flow:** Triggers on Sentinel incidents, parses and extracts account entities, posts structured incident comments, and dispatches automated email alerts to speed up triage.

## Certifications

<p align="center">
  <img src="https://img.shields.io/badge/AZ--305-0078D4?style=flat-square" alt="AZ-305">
  <img src="https://img.shields.io/badge/AZ--104-0078D4?style=flat-square" alt="AZ-104">
  <img src="https://img.shields.io/badge/AZ--500-5C2D91?style=flat-square" alt="AZ-500">
  <img src="https://img.shields.io/badge/SC--200-5C2D91?style=flat-square" alt="SC-200">
  <img src="https://img.shields.io/badge/SC--300-5C2D91?style=flat-square" alt="SC-300">
</p>
