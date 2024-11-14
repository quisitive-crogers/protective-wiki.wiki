# Best Practices for Logging in Azure

Logging is a critical component for managing, troubleshooting, and auditing applications in Azure. Here are some best practices to consider when developing for Azure:

1. **Use Azure Monitor Logs:** Collect logs from various Azure services and applications into a Log Analytics workspace for centralized management. This simplifies analysis and monitoring across your entire environment.  **See Also** [Application Insights logging with .Net](https://learn.microsoft.com/en-us/azure/azure-monitor/app/ilogger)
2. **Structured Logging:** Implement structured logging to ensure logs are machine-readable and easier to query. Use formats like JSON which allow for easy parsing and indexing. Libraries such as [Serilog](https://serilog.net/) can be employeed to streamline this process.
3. **Log Levels:** Use log levels (e.g., Trace, Debug, Info, Warning, Error, Critical) to categorize logs based on severity. This helps in managing the verbosity of logs during different phases of application lifecycle and also helps when tracking down diagnostic information for troubleshooting.
4. **Contextual Information:** Include contextual data with each log entry. This could include user IDs, session IDs, request IDs, correlationIDs, or custom properties that help in tracing and debugging issues. This will help you paint a clearer picture of the runtime environment when tracking down issues.
5. **Retention and Archiving:** Set appropriate retention policies for Azure Monitor data based on compliance requirements and business needs. Use Azure Storage for long-term retention or archiving, which is cost-effective.
6. **Security of Log Data:** Protect your log data with RBAC (Role-Based Access Control) to manage who can access log data. Note: Azure Log Analytics is encrypted at rest by default.
7. **Real-Time Monitoring and Alerts:** Set up alerts in Azure Monitor for real-time notifications on log anomalies or critical errors. This proactive approach can significantly reduce mean time to detection (MTTD) and resolution (MTTR).
8. **Instrumentation:** Instrument your applications thoroughly. One approach is to use a [task runner](#task-runners) to handle all exception handling and logging for each method.
9. **Performance Considerations:** Avoid using overly verbose logging in production environments unless necessary and always use asynchronous logging where applicable to prevent blocking application threads.

## Tools and Services

- **Azure Monitor**: For collecting, analyzing, and acting on telemetry from Azure resources.
- **Application Insights**: For application performance monitoring, which integrates well with Azure Monitor for a holistic view of your applications.
- **Azure Event Hubs**: For real-time log ingestion if you're integrating with external analytics or SIEM systems.

### Task runners

Consider using the task runner pattern to uniformly handle the logging and exception manegement of your code. A good task runner system could also enable resilience policies and other best practices automatically, letting you focus on the application logic.

**Example utilizing the Quisitive Task Runner Framework:**

```csharp
  public async Task<IActionResult> GetCatalogItem(string category, string contentKey)
  {
      return await appContext.DefaultTaskRunner.TryGetAsync<IActionResult>(appContext.Logger, async l =>
      {
          try
          {
              var content = await contentService.GetCatalogItem($"{category}/{contentKey}");

              return Ok(content);
          }
          catch (Azure.RequestFailedException rfex) when (rfex.ErrorCode == "BlobNotFound")
          {
              return NoContent();
          }
      });
  }
```
