## Place identity at the access boundary

Microsoft Entra ID provides cloud identity, sign-in, application access and identity administration. Microsoft Entra Domain Services offers managed domain capabilities such as domain join, LDAP, and Kerberos or NTLM for compatible legacy workloads. A cloud web app may use Entra ID directly. An older application that requires a traditional domain can require another option. Verify the actual protocols and management rights it needs.

Single sign-on can reuse an authenticated session across supported applications. MFA combines multiple factor categories. Passwordless methods remove the need for a reusable password in the sign-in flow. They can use cryptographic credentials unlocked by a PIN or biometric, depending on method. External identities allow controlled collaboration or customer authentication with appropriate identity configuration. A guest does not automatically get access to all tenant resources.

## Separate sign-in from Azure resource permissions

Conditional Access evaluates signals such as user, location, device or risk where available, and can block access or require controls like MFA. Azure role-based access control answers which actions a principal can perform on Azure resources at a scope. Assign the narrowest suitable scope and role. Entra directory roles govern directory administration. A person can pass sign-in policy and still lack access to read a storage account.

## Layer network, identity and posture

Zero Trust emphasizes explicit verification, least privilege and assuming breach. Defense in depth layers independent protections from identity and network boundaries to workload and data controls. Microsoft Defender for Cloud can assess cloud security posture and supply workload protection capabilities with applicable plans. Review recommendations in context and track remediation. For a catalog application, combine managed identity, scoped resource access and restricted network paths, then use monitoring and posture recommendations to test whether those layers are functioning.

## Key points

- **Microsoft Entra ID**: cloud identity, sign-in, app access and identity administration.
- **Microsoft Entra Domain Services**: managed domain features (domain join, LDAP, Kerberos/NTLM) for legacy apps.
- **SSO** reuses one sign-in across supported apps. **MFA** combines factor categories. **Passwordless** removes the reusable password (e.g. a key unlocked by PIN or biometric).
- **External identities** (guests, customers) enable collaboration. Guests don't automatically get access to everything.
- **Conditional Access**: if-then rules using signals (user, location, device, risk) to block access or require MFA.
- **Azure RBAC** = actions on Azure *resources* at a scope. **Entra directory roles** = *directory* administration. Passing sign-in doesn't grant resource access.
- **Zero Trust**: verify explicitly, use least privilege, assume breach.
- **Defense in depth**: layered protections from identity and network down to workload and data.
- **Microsoft Defender for Cloud**: assesses security posture and protects workloads, with recommendations to track.

## References

- [Official AZ-900 exam objectives](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900), accessed December 9, 2026.
- [Microsoft Entra overview](https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra), accessed December 9, 2026.
