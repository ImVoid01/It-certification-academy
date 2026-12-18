## Find the cost drivers

Azure charges can depend on service type, size, region, usage, traffic, storage, and pricing terms. A virtual machine can incur compute cost when provisioned and running, while disks or networking resources may continue costing money after compute is deallocated. Storage has capacity, access and transfer dimensions. Model the whole workload instead of calculating only the most visible component.

## Estimate before creating resources

The Azure pricing calculator lets teams choose services, region, sizes and estimated usage to model a prospective bill. Start with realistic traffic and storage estimates for a typical month, then run a peak-month scenario. Note assumptions such as number of copies, data transfer and time running. The estimate depends on those inputs and is not an invoice. Negotiated pricing, currency or usage variations can change the actual amount.

Azure Cost Management tools can analyze costs by scope, filter usage, track trends and configure budgets and alerts. Apply budget alerts to the relevant subscription or scope. A budget alert tells owners that a threshold is reached or forecast. It does not automatically stop resources by itself. Teams can design approved automated actions separately if the operational risks are acceptable.

## Make spend attributable

Tags are key-value metadata such as department, environment, or cost center. Standardize the values and decide who applies them. Tags do not inherently flow down from a subscription or resource group to every resource. Configure supported inheritance or policy as appropriate and check that the billing view reflects the desired tags. Compare actual spend against assumptions after launch. In the library, a training resource with an owner and expiry tag is easier to review than an unclassified resource with no contact.

## Key points

- Cost depends on service type, size, **region**, usage, traffic, storage and pricing terms.
- Deallocated VMs stop compute charges, but **disks and networking can keep costing money**. Model the whole workload.
- **Pricing calculator**: estimates the cost of resources *before* you create them. It's an estimate based on your assumptions, not an invoice.
- **Azure Cost Management**: analyzes actual spend, filters by scope, tracks trends and sets **budgets and alerts**.
- A budget alert **notifies**; it does not stop resources by itself.
- **Tags** are key-value metadata (department, environment, cost center) that make spend attributable.
- Tags **don't automatically inherit** to resources. Use supported inheritance or Azure Policy.
- Compare actual spend against your assumptions after launch.

## References

- [Official AZ-900 exam objectives](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900), accessed December 9, 2026.
- [Azure Cost Management and Billing](https://learn.microsoft.com/en-us/azure/cost-management-billing/cost-management-billing-overview), accessed December 9, 2026.
