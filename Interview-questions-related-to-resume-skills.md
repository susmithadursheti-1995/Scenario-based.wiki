1. How does Azure Front Door enhance performance and security?
Answer:
Azure Front Door acts as a global load balancer and application delivery network. It improves performance through edge caching and routing traffic to the nearest backend. Security is enhanced via Web Application Firewall (WAF), SSL termination, and DDoS protection. I configured custom domains, backend pools with health probes, and routing rules to ensure high availability.

2. What factors do you consider when creating App Service Plans?
Answer:
I evaluate workload type, expected traffic, scaling needs, and cost. For production, I choose Premium plans for better performance and VNet integration. For dev/test, Basic or Standard tiers suffice. I also enable autoscaling based on CPU or memory thresholds.

3. How did you build serverless workflows using Logic Apps?
Answer:
I used Logic Apps to automate ticketing and alerting workflows. For example, a workflow triggered by an Azure Monitor alert would create a ticket in ServiceNow. I used connectors like HTTP, Outlook, and Azure Functions for custom logic, and applied conditions and loops for branching logic.

4. How do you manage secrets using Azure Key Vault?
Answer:
I store secrets, certificates, and keys in Key Vault and use RBAC or access policies to control access. Applications retrieve secrets using managed identities, eliminating hardcoded credentials. I also enable logging to monitor access and integrate Key Vault with CI/CD pipelines for secure deployments.

5. How do you optimize cloud resources?
Answer:
I use Azure Advisor and cost analysis tools to identify underutilized VMs, unused disks, and over-provisioned services. I downsize VMs, switch to consumption-based plans for serverless services, and clean up orphaned resources. This has reduced costs by 20–30% in some environments.

🚀 DevOps & CI/CD
6. Describe your CI/CD pipeline for Java apps in AKS.
Answer:
I used Azure DevOps pipelines with Maven for build, Docker for containerization, and Helm for deployment. The pipeline included stages for build, test, image push to ACR, and Helm-based deployment to AKS. I implemented rollback strategies and monitored deployments using Prometheus and Grafana.

7. How do you troubleshoot pipeline failures?
Answer:
I check logs in Azure DevOps, validate YAML syntax, and isolate the failing task. Common issues include missing environment variables, authentication errors, or resource limits. I once resolved a failure caused by a stale Docker image by enforcing cache busting and tagging strategies.

8. What branch protection rules have you implemented?
Answer:
I enforce pull request reviews, require successful builds before merging, and restrict direct pushes to release branches. I also enable status checks and limit who can approve PRs. This ensures code quality and prevents accidental merges.

9. How do you use Terraform for infrastructure provisioning?
Answer:
I write modular Terraform code with conditional logic using count, for_each, and locals. For example, I created a reusable module for storage accounts that conditionally enables private endpoints. I use remote state with Azure Storage and lock files to prevent concurrent changes.

10. How do you automate VM patching?
Answer:
I use Azure Automation Update Management. VMs are grouped by tags, and patch schedules are defined with maintenance windows. I configure pre- and post-scripts for validation and use Log Analytics to monitor compliance.

🔐 Identity & Access Management
11. How do you configure IAM for DLs and role assignments?
Answer:
I assign roles at resource group or subscription level using Azure RBAC. For DLs, I use Microsoft Entra ID groups and assign them roles like Contributor or Reader. I follow least privilege principles and periodically audit access using Access Reviews.

12. How do you register apps in Entra ID for DevOps integration?
Answer:
I register the app in Entra ID, configure redirect URIs, and grant API permissions for Azure DevOps. I generate client secrets or use certificates for authentication. This enables secure service connections in pipelines.

🧠 Database & Networking
13. How do you manage Azure SQL access and restore environments?
Answer:
I use Active Directory authentication for access control and assign roles like db_datareader. For restores, I use point-in-time restore or geo-restore from backups. I validate restored environments with test queries and integrity checks.

14. How do you design VNet and subnet configurations?
Answer:
I segment VNets by environment (prod, dev) and use subnets for isolation (e.g., app, DB, gateway). I configure NSGs and route tables for traffic control. I also enable service endpoints or private links for secure access to PaaS services.

15. How do you troubleshoot connectivity issues in Azure Functions?
Answer:
I check App Settings, VNet integration, and DNS resolution. I use Application Insights for telemetry and diagnose outbound connectivity using Kudu console. One issue involved a misconfigured subnet NSG blocking outbound traffic, which I resolved by updating rules.
