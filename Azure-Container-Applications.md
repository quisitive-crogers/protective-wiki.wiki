# Azure Container Applications

**Azure Container Applications** (ACA) is Microsoft's fully managed container service designed for running microservices, APIs, or any containerized applications with ease and at scale. It allows for the deployment of easily scalable and secured container applications and environments without the complexity of Azure Kubernetes Services.

## Azure Container Environments

### Purpose

- An **Azure Container Environment** serves as a secure boundary around a group of container apps, providing a consistent and isolated execution context.

### Features

- **Virtual Network Integration:** By default, environments come with a managed Virtual Network (VNet), isolating your apps' network traffic. You can also use your own VNet for more control.
- **Scaling Context:** Environments define the scaling limits for the container apps within them, although scaling is managed at the app level.
- **Security:** They act as a security and networking boundary; apps within the same environment can communicate securely.
- **Managed Services:** Includes automatic OS updates, resource balancing, and failover procedures.

### Environment Configuration

- When creating an environment, specify whether it will be for external or internal access only. External environments can have public ingress, while internal ones are strictly for internal communication. Note that this does not necessarilly expose all containers inside the environment to the public as ingress is controller at the application level.

## Ingress

### Ingress Overview

- Ingress in Azure Container Apps refers to how external traffic reaches your container apps. It's managed by an Envoy proxy under the hood, providing features like load balancing, TLS termination, and routing.

### Types of Ingress

- **External:** Allows public access to your app. Useful for web applications or APIs meant to be accessed over the internet. Note, this also means exposure to services like App Gateway or APIM. If you have an application that will be communicating outside of the Container Environment, the Environment must be set to allow external ingress and that apop must be set to external, even if it is not actually available to the public due to other networking or firewall rules.
- **Internal:** Restricts access to within the environment, perfect for microservices communicating among themselves.

### Ingress Configuration

- **DNS:** You can configure custom DNS or use the provided Azure-managed domain.
- **HTTP/TCP:** Supports both HTTP and TCP traffic, with built-in HTTPS for HTTP, automatically redirecting HTTP to HTTPS.
- **Traffic Splitting:** For A/B testing or Blue/Green deployments, you can split traffic between different revisions of your app.

### Security

- Implement OAuth2 or client certificates (mTLS) for secure access, although mTLS is not yet supported directly through the ingress controller.

## Dapr Usage in Azure Container Apps

### What is Dapr?

- **Distributed Application Runtime** (Dapr) simplifies building microservices by providing a set of APIs for common challenges like state management, service invocation, pub/sub, and secrets management.

### Integration with ACA

- Dapr can be enabled per container app, providing a sidecar container for each app that uses Dapr. This sidecar handles the Dapr APIs.

### Benefits

- **Service-to-Service Communication:** Dapr enables service discovery and secure communication between services.
- **Resiliency:** Offers features like retries, circuit breakers, and fallbacks.
- **Portability:** Your services remain portable across different cloud environments or on-premises, thanks to Dapr's abstraction layer.

### How to Use

- **Enable Dapr:** When creating or updating a container app, you can enable Dapr through the Azure CLI, Bicep templates, or the Azure Portal.
- **Dapr Components:** Configure components like state stores (e.g., Cosmos DB), pub/sub systems (e.g., Azure Service Bus), etc., through Dapr’s component model.

## Scaling

### Automatic Scaling

- Azure Container Apps support auto-scaling based on:
  - **HTTP Traffic**: Scale based on the number of requests.
  - **Events**: Using KEDA (Kubernetes Event-driven Autoscaler) for scaling based on events from services like Azure Service Bus or Redis Streams.
  - **CPU/Memory**: Traditional metrics-based scaling.

### Configuration

- **Zero to Many**: Most apps can scale down to zero instances when idle, reducing costs significantly.
- **Custom Scaling Rules**: You can define custom rules using any KEDA-supported scaler, allowing for fine-grained control over scaling behavior.

### Considerations

- **Min/Max Replicas**: Define the minimum number of instances to prevent scaling to zero if not desired, and set a max to limit resource consumption.
- **Dapr and Actors**: When using Dapr Actors, remember scaling to zero isn't supported as actors need to maintain state.

### Scaling Jobs

- For batch or long-running processes, use Container Apps Jobs which can also be auto-scaled based on events or triggers.

## Additional Tips

- **Environment Variables**: Use environment variables for configuration, especially for sensitive information, leveraging Azure Key Vault for secrets management.

- **Logging and Monitoring**: Integrate with Azure Monitor and Application Insights for comprehensive logging and diagnostics. Switch from console logging to these services for cloud-native applications.

- **Security**: Employ managed identities for secure service-to-service communication and authentication to Azure resources.

- **Deployment Strategies**: Use revisions for safe deployment practices like traffic splitting for A/B testing or gradual rollouts.

Azure Container Applications provide a flexible, managed platform for deploying containerized applications, leveraging many of Azure's capabilities while abstracting away much of the underlying infrastructure management. By understanding how to use environments, ingress, Dapr, and scaling, developers can build resilient, scalable, and secure applications tailored for cloud-native scenarios.
