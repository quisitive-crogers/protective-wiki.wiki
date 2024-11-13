# Managed Identities and Service Connections in Azure

## **Managed Identities**

Managed Identities in Azure provide an identity for applications to use when connecting to resources that support Azure Active Directory (Azure AD/Entra ID) authentication. This identity is managed by Azure, eliminating the need for developers to handle credentials. There are two forms of Managed Identities:

- **System-Assigned Managed Identity:**
  - Automatically created and tied to the lifecycle of an Azure resource (e.g., Virtual Machines, Azure Functions).
  - Cannot be shared across resources; it's unique to the resource it's enabled on.

- **User-Assigned Managed Identity:**
  - Created as a standalone Azure resource.
  - Can be used by multiple Azure resources, offering flexibility in scenarios where the same identity needs to be used across different components of an application.

**Benefits:**

- **Security:** No need to manage credentials or keys, reducing the risk of credential theft.
- **Simplification:** Reduces the complexity of managing identities for applications.
- **Compliance:** Easier to maintain compliance as secrets don't need to be stored within application code.

## **Service Connections**

Service Connections in Azure DevOps are used to define connections to external services like Azure subscriptions, Azure Application Configuration, Azure Storage, etc., which allow the client services & applications to interact with these services securely.

**Types of Service Connection Authentication:**

- **Service Principal Authentication:** Traditional method involving client ID and secret or certificate. No longer recommended.
- **Managed Identity Authentication:** Uses Managed Identities for authentication, enhancing security by not requiring manual credential management.

## **Managed Identities & Service Connections as Best Practices**

It is considered a best practice to use Managed Identities and Service Connections for securing communication between services within Azure. The reasons for this are:

1. **Enhanced Security:** Eliminates the need for hardcoded credentials or secrets in applications or pipelines, thus improving security posture.

2. **Simplified Management:** Managed by Azure, reducing administrative overhead associated with identity management.

3. **Scalability:** Easily scale applications without worrying about identity sprawl or credential management.

4. **Cost-Effective:** Reduces the need for third-party secret management solutions like Azure Key Vault for basic scenarios.

5. **Integration with Azure Services:** Works seamlessly with services supporting Azure AD authentication, like App Configuration, Storage, Key Vault, SQL Database, etc.

## **Setting Up Managed Identities**

**Enabling System-Assigned Managed Identity:**

- Navigate to your Azure resource (e.g., VM, Web App).
- Under settings, go to "Identity" and toggle "System assigned" to On, then save.

**Creating and Assigning User-Assigned Managed Identity:**

1. **Create the Identity:**
   - Go to Azure portal, search for "Managed Identities", and create a new user-assigned identity.
2. **Assign to Resource:**
   - Go to your resource, enable "User Assigned" under "Identity", and link your identity.

**Using Managed Identity in Code:**

Applications can request tokens from the Azure Instance Metadata Service (IMDS) to authenticate to other Azure services.

```bash
curl 'http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/' -H Metadata:true
```

However, dotnet includes extensions that enable you to easily set up the identity of the application within the code. This class allows you to use System-Assigned Managed Identities, User-Assigned Managed Identities, or even Interactive Browser Credential to impersonate an authenticated user. You can see how this is done on the [DefaultAzureCredential Class](https://learn.microsoft.com/en-us/dotnet/api/azure.identity.defaultazurecredential) page.

## **Setting Up Service Connections with Managed Identities**

- Navigate to your Azure Resource (e.g. VM, Web App).
- Under settings, go to "Service Connector" and click Create.
- Select the Service Type of the target service (e.g. Key Vault). The rest of the Basic form will self-populate and select the first available Key Vault. Change any of the fields as needed and click Next
- Select either System assigned managed identity or User assigned managed identity
- Complete the rest of the Authentication form as needed, including any role assignments inside the foldable "Advanced" section. Click Next.
- By default, the 'Configure firewall rules to enable access to target service" option is selected. If an alternative configuration is desired, it can be created in the Settings > Networking section of the Azure Resource.
- Finish the Service Connection creation by clicking the Review and Create button and then Creating it.  Note: Some services (i.e. Azure SQL) require additional configuration to complete the connector.  Those instructions will be presented after the initial creation is completed)

### **Permissions and Access Control:**

- Use Azure Role-Based Access Control (RBAC) to assign roles to the Managed Identity for accessing other Azure resources.
- Ensure the principle of least privilege is followed, granting only necessary permissions.
