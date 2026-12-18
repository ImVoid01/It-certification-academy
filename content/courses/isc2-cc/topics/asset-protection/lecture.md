## Keep inventory useful from purchase through disposal

A useful asset record identifies the device or service, owner, location or tenant, sensitivity, version, and support status. Include software, cloud subscriptions, service identities, and AI components such as models or hosted endpoints. An inventory links alerts to business importance and makes it possible to decide who approves changes. Reconcile the register against what is deployed so abandoned resources do not disappear from oversight.

## Set and maintain a baseline

A configuration baseline records the approved state for a class of assets. A workstation baseline may specify supported operating systems, encryption status, and approved management settings. Configuration management keeps settings known and identifies drift. Change management controls how a proposed change is assessed, authorized, tested, deployed, and reviewed. Include a rollback or recovery plan and capture evidence of results. Emergency changes may have a faster approval path with required follow-up review.

For example, an AI model update can change behavior even when surrounding software is unchanged. Record the artifact version, deployment settings, test results, and approval. Monitor after release and retain an approved fallback where practical. Treat unauthorized drift as an investigation item before overwriting something the business may depend on.

## Plan for end of support

End of life or end of vendor support reduces access to fixes and assistance. Confirm the dates and support terms, then replace the asset or use a formally accepted time-limited exception with compensating safeguards. On retirement, transfer needed records, revoke credentials, sanitize media, and update the inventory. Confirm that scheduled jobs and monitoring have been removed so retirement does not leave hidden operational dependencies.

## Key points

- A useful **asset inventory** records the item, owner, location or tenant, sensitivity, version and support status. Include software, cloud subscriptions, service identities and AI models.
- Reconcile the inventory against what is actually deployed so nothing goes unmanaged.
- **Baseline** = the approved configuration for a class of assets. **Configuration management** detects drift from it.
- **Change management**: assess → authorize → test → deploy → review, with a rollback plan and recorded evidence. Emergency changes still get a follow-up review.
- AI model updates are changes too: record the version, settings, tests and approval, and keep a fallback.
- Investigate unauthorized drift before overwriting it.
- **End of support** means no more fixes: replace the asset or accept a time-limited exception with compensating controls.
- At retirement: transfer needed records, revoke credentials, sanitize media, update the inventory and remove scheduled jobs and monitoring.

## References

- [Official ISC2 CC exam objectives](https://www.isc2.org/certifications/cc/cc-certification-exam-outline), accessed December 9, 2026.
- [NIST SP 800-88 Rev. 2, Guidelines for Media Sanitization](https://csrc.nist.gov/pubs/sp/800/88/r2/final), accessed December 9, 2026.
