# Best Practices for Azure Development

When coding in .NET for cloud deployment, particularly on platforms like Azure, there are several best practices to consider to ensure your applications are secure, scalable, performant, and cost-effective. Here's a list of key considerations:

## Design for Scalability

- **Microservices:** Consider breaking down your application into [microservices](https://azure.microsoft.com/en-us/solutions/microservice-applications). This allows for easier scaling of individual components rather than scaling an entire application.
- **Stateless Services:** Design services to be stateless where possible. This makes scaling out easier since any instance can handle any request. Where session is necessary, consider using a caching solution such as [Azure Cache for Redis](../AzureContainerApplications.md#azure-cache-for-redis-rediscache).
- **Horizontal Scaling:** Code with the assumption that your application will scale horizontally, meaning it can run on multiple instances.

## Use Azure Services Wisely

Azure offers a wide array of services, including several that might perform overlapping functions. These services come with varying cost structures and performance characteristics. To determine the most suitable services for your specific application needs, please refer to the [Catalogue of Azure Services](Azure-Services-Catalog.md).

## Configuration Management

- **Configuration Settings:** Store configuration in Azure App Configuration or Environmental Variables rather than in app settings or source code. [**See Also** - Quickstart: Create an ASP.NET Core app with Azure App Configuration](https://learn.microsoft.com/en-us/azure/azure-app-configuration/quickstart-aspnet-core-app)
- **Environment Variables:** Environmental variables should only be used in cases where Azure App Configuration is not accessible or to house the connection string to the Azure App Configuration Service. These connection strings should also be included as parameters in the deploy IaC scripts and NOT checked into the application's code repository.
- **Secrets Management:** Never hardcode secrets like connection strings or API keys. Use Azure Key Vault for secure storage and Azure App Configuration to reference these value. [**See Also** - Tutorial: Use Key Vault references in an ASP.NET Core app](https://learn.microsoft.com/en-us/azure/azure-app-configuration/use-key-vault-references-dotnet-core)

## Asynchronous Programming & Resilience

- **Async/Await:** Leverage asynchronous programming patterns to handle I/O-bound operations efficiently, which is crucial for cloud scalability.
- **Retry Logic:** Transient failures happen, particularly in cloud environments. Implement retry patterns with exponential backoff for handling these failures gracefully. Consider using the [Polly](https://thepollyproject.azurewebsites.net/) or [Microsoft.Extensions.Http.Resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience) libraries to simplify the execution of this task
- **Circuit Breaker Patterns:** Protect against cascading failures by implementing circuit breakers for external service calls. The same libraries used for Retry Logic can be of use here.

## Performance Optimization

- **Caching:** Use Azure Cache for Redis or in-memory caching to enhance performance by decreasing latency and reducing the load on your datastores. However, keep in mind that in-memory caching might lead to data inconsistencies as your application scales, so evaluate this risk prior to adopting an in-memory caching solution.
- **Optimize for Cold Starts:** For serverless environments, optimize your code to handle cold starts gracefully, especially in Azure Functions, by removing unused dependencies, reducing initialization work, employing warm-up strategies, etc.

## Security

- **Authentication & Authorization:** Implement OAuth authentication with Azure Entra ID wherever feasible to enhance security and streamline identity management.
  - For Machine-to-Machine (M2M) Authentication: Assign a client ID and client secret to both internal and external machine customers for secure authentication.
  - For External Human Customers: Utilize Microsoft Entra External ID (formerly known as Azure B2C) to manage accounts. These accounts will authenticate using standard OAuth protocols, ensuring a seamless and secure experience.
  - Internal Authentication: Internal Protective account holders should authenticate using a similar OAuth-based method with Microsoft Entra ID for consistency and security.
  - Service-to-Service Authentication within Azure: Leverage [Azure Managed Identities and Service Connectors](Managed-Identities.md) to authenticate services securely, removing the need for hardcoded credentials and simplifying credential management.
- **Secure Coding Practices:** All applications should be funneled through the Checkmarx scanner to ensure security best practices are being met. Consider making this step a PR gate to ensure that security is always considered as part of the code review process.

## Monitoring and Diagnostics

- [**Logging:**](Logging.md) Properly instrument your code with logging using appropriate context and logging levels.
- **Application Insights:** Integrate with Azure Monitoring/Application Insights for application performance monitoring, diagnostics, and analytics. However, consider using console or file-based logging when developing locally. This can be implemented using a configuration value.
- **Correlation IDs:** Consider using a correlation ID for applications where information is passed from one application to another. This will allow tracking of a request in Azure Monitor from start to finish. The [CorrelationId](https://www.nuget.org/packages/CorrelationId/) library is useful for this task.

## Dependency Management

- **Package Management:** Make use of Dependabot or other dependency management tools to ensure that vulnerable or deprecated dependencies are identified and remediated.
- **Containerization:** The default approach for Protective is to containerize applications and deploy them via [Azure Container Applications](Azure-Container-Applications.md). This allows for less variability between local development and deployed instances and prvents "WOMM Certified" (Works on my Machine) challenges. For tips on how to setup and develop against containers, check out the **[How to develop locally in Containers wiki](How-To-Develop-In-Containers.md)**.

## Continuous Integration and Deployment (CI/CD)

- **Automate Deployments:** All applications should be built and deployed by way of GitHub Actions. If approvals are required to deploy code to a particular environment (i.e. Test or Prod), then the required approvers should be managed via a role or group rather than direct assignment of accounts.
- **Infrastructure as Code:** All application infrastructure/resources should be deployed by way of Infrastructure as Code templates (Bicep is the current standard). This allows the application infrastructure and configuration to make across each environment.

## Cost Efficiency

- **Optimize Resource Usage:** Use Azure Monitor and Cost Management tools to identify underutilized resources. Employ auto-scaling to match resource allocation with demand.
- **Serverless When Possible:** Whenever possible, utilize serverless/consumption models rather than dedicated, "always-on" services.

These practices not only prepare your .NET applications for cloud deployment but also help in maintaining them effectively in the cloud, leveraging the full potential of platforms like Azure. Remember, the cloud environment is dynamic, so your applications should be designed to handle changes in load, availability, and scalability with ease.
