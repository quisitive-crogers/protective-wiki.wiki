# Migration Methodology

Our approach to migrating applications to Azure is structured in several key stages, each designed to ensure a smooth transition while minimizing downtime and maintaining application integrity. This methodology ensures that each application migration is methodically approached, allowing for adjustments and improvements based on real-world feedback, schedules, & evolving best practices.

## Assessment

- [**App Decision Tree:**](Application-Decision-Tree.md) Determine the appropriate architecture for the application post-migration.
- **Readiness Checklist:** Include the latest AppCat [results in source control](https://gitlab.com/tgdp/templates/-/issues) to ensure readiness for migration. **See Also:** [What is App Cat?](What-Is-App-Cat.md)
- **Checkmarx One Scan:** Perform security scans to identify vulnerabilities before migration. **See Also:** [What is Checkmarx One?](What-Is-Checkmarx-One.md)
- **Cost Estimate:** Estimate the financial impact of the migration using tools such as the [Azure Calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- **App Network Designs:** Finalize network architecture to support the application on Azure.
- [**Create Target State Diagram:**](Reference-Diagrams.md) Visualize the future state of the application in Azure (starter ref diagrams available).
- **Create Detailed Migration Plan:** Create a detailed migration plan ([using template](Migration-Plan-Templates.md)) for the application migration, including start date and estimated T+ dates.

## Remediation

- **AppCat Remediation:** Resolve all mandatory issues identified during the AppCat scan.
- **Checkmarx One - Critical/High Issue Remediation:** Address all critical and high priority issues found in Checkmarx security scans.
- **[Repo Redesign:](Repository-Design.md)** Optimize source control repositories for Azure compatibility.
- **Upgrade LTS:** Upgrade applications to the latest [Long Term Support version of .NET.](https://versionsof.net/)
- **Upgrade NuGet Packages:** Keep dependencies up-to-date to prevent compatibility issues.
- **Secrets Removal:** Eliminate hard-coded secrets from source code. **See Also:** [Configure Applications with App Configuration and Key Vault](https://learn.microsoft.com/en-us/samples/azure/azure-sdk-for-net/app-secrets-configuration/?tabs=visualstudio)
- [**Health Checks:**](Health-Check.md) Implement runtime health checks.
- [**Logging Configuration:**](Logging.md) Implement consistant and configurable logging.
- **URL Hardcoding:** Move static URLs to configuration for flexibility.
- **Configuration Storage:** Properly store configuration settings. **See Also:** [Quickstart: Create an ASP.NET Core app with Azure App Configuration](https://learn.microsoft.com/en-us/azure/azure-app-configuration/quickstart-aspnet-core-app)
- [**Implement Best Practices:**](Best-Practices-For-Azure-Development.md) (Optional) Update the code to utilize best practices for cloud computing (Configuration, Resiliency, Caching, Scaling, etc. )

## Execution

- [**Pipeline Build:**](Pipeline-Builds.md) Develop necessary Dockerfiles, Kubernetes manifests, and document commands for containerization and deployment.
- **Sandbox and Landing Zone Creations ([If Required](Sandbox-Landing-Zone-Decision-Tree.md)):** Set up environments for testing and deployment.

## Testing

- **Verify Health and Functionality:** Conduct thorough tests to ensure the application works as expected in the Azure environment.

## Deployment

- **Execute Pipeline:** Confirm deployment of the application to Test and Production through automated pipelines.

## Cutover

- **Migration Plan Documented:** Follow the detailed migration plan for seamless data and application transfer.
- **Ensure Customer Awareness:** Ensure any customers of the app have been notified of the cutover date and are prepared.
- **Migrate Data:** Ensure all data is moved accurately and securely to Azure databases.

## Decommission

- **Turn off/Decommission Legacy Application:** Safely shut down and remove the old system once the new Azure environment is verified operational.
- **Compelete Application Migration Summary Report:** Complete the post-migration summary report ([using template](Migration-Closeout-Report-Template.md)).
