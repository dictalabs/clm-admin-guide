# Check Certificates Against Your Security Policy

**Goal:** every certificate is checked against your security policy, such as minimum key size, allowed algorithms and required fields. Weak certificates are flagged, or blocked before they are issued.

**Who:** a CLM administrator or the security team.

## When to use this

- Your policy sets a minimum key size or bans old algorithms.
- You must follow the CA/Browser Forum baseline rules or another standard.
- You want a compliance score for each certificate and for the whole inventory.

## How it works

![Check certificates against your security policy](images/uc_compliance_flow.svg#only-light)
![Check certificates against your security policy](images/uc_compliance_flow_dark.svg#only-dark)

A **compliance rule** is one check, such as a minimum RSA key size. A **compliance profile** groups rules: **Pre-Request** rules run before a request is issued, and **Post-Issuance** rules run against the issued certificate. A **Warning** rule logs the problem, and a **Blocking** rule denies the request or certificate. The profile is attached to a CA connector, so every certificate issued through it is checked.

## Before you start

- Decide what your policy requires, for example RSA keys of at least 2048 bits, no SHA-1, a SAN on every TLS certificate, and a maximum validity.
- A CA [connector](connectors.md) to attach the profile to.

## Steps

1. **Review the built-in rules.** In [Compliance Profiles](compliance_profiles.md), open the **Compliance Rules** tab. It lists rules such as allowed key algorithms, SAN required, maximum validity and RSA key size.
2. **Add your own rules.** Click **Create Rule** (see [Creating a compliance rule](compliance_profiles.md#creating-a-compliance-rule)):
    - **Execution Phase** — **Pre-Request** to stop a bad request, or **Post-Issuance** to check the issued certificate.
    - **Severity Level** — **Warning** or **Blocking**.
    - **Condition** — e.g. `keySize > 2048`.
3. **Create the profile.** Click **Create Profile** (see [Creating a compliance profile](compliance_profiles.md#creating-a-compliance-profile)), set a **Passing Score**, and toggle on the Pre-Request and Post-Issuance rules to include.
4. **Attach it to the CA connector.** Edit the [connector](connectors.md) and select the profile under **Compliance Profiles**.

!!! tip
    Start new rules as **Warning**. Check the **Analytics** tab for how often they fail, then change them to **Blocking** once teams have fixed their requests.

## Check the result

- Each certificate's [detail page](certificates.md#viewing-and-managing-a-certificate) shows how it scores against the profile.
- The [Dashboard](index.md#compliance-status) shows the compliance status of the inventory.
- The **Analytics** tab shows how many rule checks passed, warned or were blocked, and the rules that fail most.

## Related

- [Compliance Profiles](compliance_profiles.md)
- [Enforce issuance rules and two-person approval](uc_policy_approval.md) — key type, validity and name limits on certificate profiles.
- [Find every certificate on your network](uc_discover_network.md)
