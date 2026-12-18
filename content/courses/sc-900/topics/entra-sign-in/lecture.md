## Enroll evidence the service can verify

An identity claim names an account. Authentication checks a credential or other proof. Entra supports authentication methods that vary with policy, platform and licensing. Methods can include passwords, Microsoft Authenticator, passkeys or FIDO2 security keys, Windows Hello for Business and other options. Check the tenant’s enabled methods and what a particular policy requires.

MFA requires evidence from multiple factor categories. A password paired with a supported device proof can satisfy two categories. A phishing-resistant method such as a properly used passkey uses cryptography tied to the legitimate service. Passwordless describes sign-in that does not require a reusable password. It can reduce some risks without removing the need for safe enrollment, recovery and device handling.

## Manage passwords and recovery intentionally

Microsoft Entra Password Protection checks password changes against prohibited or weak password patterns using available banned-password protections. Entra can support self-service password reset when enabled for eligible users and when reset methods are registered. In hybrid deployments some configurations can write password changes back to on-premises directories. Confirm availability, roles and integration before assuming writeback.

Do not confuse protection at password creation with detection at sign-in. A disallowed-password check helps prevent predictable choices. MFA adds evidence at sign-in. Risk-based controls look at context and signals that can indicate compromise. Strong passwords remain important when legacy methods or recovery paths still accept them.

## Choose for the work situation

A library with desk workers on shared devices should test enrollment and recovery for the chosen method. Explain how to report unexpected sign-in prompts and lost authenticators. Test how staff regain access without weakening identity proof. A tenant-wide policy change should be staged with appropriately managed emergency access and monitored sign-in results.

## Key points

- Entra authentication methods include passwords, **Microsoft Authenticator**, **passkeys / FIDO2 security keys** and **Windows Hello for Business**. Availability depends on policy and licensing.
- **MFA** = evidence from multiple factor categories.
- **Phishing-resistant** methods (e.g. passkeys) use cryptography tied to the real service.
- **Passwordless** = no reusable password at sign-in. It still needs safe enrollment, recovery and device handling.
- **Entra Password Protection** blocks weak or banned passwords *when they're created or changed*.
- **Self-service password reset (SSPR)** lets eligible users reset passwords with registered methods. **Password writeback** can push changes to on-premises AD in some hybrid setups.
- Three different layers: password protection (prevention at creation), MFA (evidence at sign-in), risk-based controls (contextual signals).
- Test enrollment and recovery for real work situations (shared devices, lost authenticators). Stage tenant-wide changes with emergency access accounts.

## References

- [Official SC-900 exam objectives](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-900), accessed December 9, 2026.
- [Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview), accessed December 9, 2026.
