## Ask which kind of signal you need

Azure Advisor analyzes supported deployments and makes recommendations in categories such as cost, security, reliability, operational excellence, and performance. It can identify an opportunity to resize a resource or apply a reliability improvement. Evaluate business requirements before accepting a recommendation. A machine with low average utilization might still need reserved capacity at a predictable peak or when another branch fails.

Azure Service Health communicates service issues, maintenance and advisories that may affect relevant subscriptions and services. The public Azure status page offers a broader platform view. Resource Health can help examine the state of a particular supported resource. A vendor incident can explain a regional symptom. It does not rule out an independent defect in the application.

## Monitor your own service behavior

Azure Monitor collects and analyzes telemetry using metrics and logs across supported sources. Log Analytics supports querying collected log data, commonly with Kusto Query Language. Azure Monitor alerts evaluate conditions and can invoke actions through configured action groups. Application Insights is an application performance monitoring capability used to investigate requests, dependencies, errors and latency in instrumented applications.

Imagine that a book-search page becomes slow. Check application latency and dependencies in Application Insights. Query relevant logs to see which requests fail. Set an alert for a meaningful threshold and sustained duration. Check Service Health if several unrelated workloads in the same region fail at once. Review Advisor later for recommended long-term improvements. Separate immediate evidence and response from recommendations for future changes.

## Key points

- **Azure Advisor**: recommendations for **cost, security, reliability, operational excellence and performance**. Check them against business needs before acting.
- **Azure Service Health**: Azure issues, planned maintenance and advisories affecting *your* subscriptions. **Azure status page**: global platform view. **Resource Health**: one specific resource.
- An Azure incident doesn't rule out a bug in your own app.
- **Azure Monitor**: collects and analyzes **metrics and logs**.
- **Log Analytics**: query logs, usually with **KQL** (Kusto Query Language).
- **Alerts**: trigger on conditions and call **action groups**.
- **Application Insights**: application performance monitoring (requests, dependencies, errors, latency).
- Rule of thumb: Monitor and App Insights for *now* (respond), Advisor for *later* (improve).

## References

- [Official AZ-900 exam objectives](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900), accessed December 9, 2026.
- [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview), accessed December 9, 2026.
