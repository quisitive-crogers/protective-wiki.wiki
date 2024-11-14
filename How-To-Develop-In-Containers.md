# How to Develop in Containers

## Tips and Tricks

### Project Setup and Containerization

- **Use Docker Support in Visual Studio:** Enable Container support when creating a new project or add it to an existing project. To add this feature to an existing prohect, use the Add > Container Orchestration Support or the Add > Docker Support options from the project's right-click context menu. This adds a default Dockerfile (if you chose that as your preferred orchestration method) and modifies the project file to indicate the target container OS and includes a package reference to the `Microsoft.VisualStudio.Azure.Containers.Tools.Targets` package.

- **Dockerfile Best Practices:** Keep your Dockerfiles efficient and lean. Remember that the Dockerfile is effectivly instructions on how to build the 'virtual hard drive' that the container is running. If you can move common functionality into the base image and not have to execute it every time a container is built, that will improve cold-start performance of your container apps. See the [Dockerfile Reference](#dockerfile-reference) section for example Dockerfiles.

### Local Development with Mock Azure Services

It is important to consider that your Azure resources may not be available for you to code and test against when developing locally. This is especially true in cases where IaC (Infratructure as Code) is being used to manage the creation and update of services in Azure. In this situation, use of alternate or mock services is important to ensure that your containerized applications still behave as they would in the cloud, but use your local system's resources. Consider these options:

- **Azurite:** Azurite is an open-source Azure Storage API emulator that is included with Visual Studio 2022. It's perfect for local testing of Azure Blob, Queue, and Table storage services. It can be targetted locally via a "UseDevelopmentStorage=true" connection string.

    ```csharp
    //Connection string for Local Development is => "UseDevelopmentStorage=true";
    
    services.AddAzureClients(clientBuilder =>
    {
        var azureStorageConnectionString = configuration.GetConnectionString("AzureStorage");
        clientBuilder.AddBlobServiceClient(azureStorageConnectionString!);
    });

    ```

    However, it should be noted that this won't work in a containerized environment since the container won't be running the Azurite service (it will be running on the host machine or as a separate container in Docker Desktop). To work around this, you will need to configure the connection string to use the `host.docker.internal` alias.

    ```csharp
    DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://host.docker.internal:10010/devstoreaccount1;QueueEndpoint=http://host.docker.internal:10011/devstoreaccount1;
    ```

    Note: the AccountName and AccountKey are well known values for development useage only. If you are configuring your application to use a [Managed Identity](Managed-Identities.md), you should set up your environmental variables with that account name and key.

- **LocalDB or SQL Server Express:** For SQL Database, use LocalDB or SQL Server Express for development, which can closely mimic Azure SQL Database's behavior. For containerized applications, you can host this development database on your host or in a separate container and then connect via a normal connection string using the 'host.docker.internal' DNS alias.

- **Azure App Configuration:** Best practice for Azure App Configuration is to use separate services for each Environment and use CI/CD pipelines to update the configurations for those environments as needed.  With this in mind, given there is no local emulator for Azure App Configuration such as Azurite, the simplest way to handle App Configuration integration for containerized applications is to set up an Azure App Configuration service for the Development environment and pull directly from there. Alternatively, you can use a file based "appsettings.development.json" file and exclude the AddAzureAppConfiguration from the startup process by checking the environment variable.

- **Azure Key Vault:** Similar to Azure App Configuration, there is no local emulator for Azure Key Vault that is officially supported by Microsoft. Given this, it is simplest to set up a common Key Vault to be used by the Development teams and reference it directly.

### Logging

Application Insights/Monitor is the preferred method for logging runtime diagnostics for applications running in Azure, but you might not have access to nor want to use an Application Insights environment for development. Fortunately, the logging services provided by the `Microsoft.ApplicationInsights.AspNetCore` package make use of the dotnet ILogger framework, which makes switching between console for local development logging and application insights for deployed applications a simple matter of checking the build Environment.

- **Configuration:**

    ```csharp
    if(builder.Environment.IsDevelopment){
        builder.Logging.AddConsole();
    }
    else {
        builder.Services.AddApplicationInsightsTelemetry();
        builder.Logging.AddApplicationInsights(
                configureTelemetryConfiguration: (config) =>
                    config.ConnectionString = builder.Configuration.GetConnectionString("AppInsights"),
                    configureApplicationInsightsLoggerOptions: (options) => { }
            );
    }
    ```

## Dockerfile Reference

### Default Dockerfile created by Visual Studio 2022

```dockerfile
    # This stage is used when running from VS in fast mode (Default for Debug configuration)
    FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
    USER app
    WORKDIR /app
    EXPOSE 8080
    EXPOSE 8081

    # This stage is used to build the service project
    FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
    ARG BUILD_CONFIGURATION=Release
    WORKDIR /src
    COPY ["ExampleContainerSupport/ExampleContainerSupport.csproj", "ExampleContainerSupport/"]
    RUN dotnet restore "./ExampleContainerSupport/ExampleContainerSupport.csproj"
    COPY . .
    WORKDIR "/src/ExampleContainerSupport"
    RUN dotnet build "./ExampleContainerSupport.csproj" -c $BUILD_CONFIGURATION -o /app/build

    # This stage is used to publish the service project to be copied to the final stage
    FROM build AS publish
    ARG BUILD_CONFIGURATION=Release
    RUN dotnet publish "./ExampleContainerSupport.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

    # This stage is used in production or when running from VS in regular mode (Default when not using the Debug configuration)
    FROM base AS final
    WORKDIR /app
    COPY --from=publish /app/publish .
    ENTRYPOINT ["dotnet", "ExampleContainerSupport.dll"]
```

### Default Dockerfile for Protective applications

TODO: Get a copy of the Dockerfile
