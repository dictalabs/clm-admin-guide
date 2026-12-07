# Enforce Issuance Rules and Two-Person Approval

**Goal:** every certificate request follows your rules for CA, validity, key types and names, and sensitive certificates need two people to approve them before they are issued.

**Who:** a CLM administrator sets up the profiles; approvers review the requests.

## When to use this

- You want to stop certificates being issued for domains you don't own, or with weak keys or long validity.
- Your security policy requires a second person to approve some certificates, for example public TLS, code signing or client authentication certificates.
- Auditors ask who approved a certificate and under which rules.

## How it works

![Enforce issuance rules and two-person approval](images/uc_policy_approval_flow.svg#only-light)
![Enforce issuance rules and two-person approval](images/uc_policy_approval_flow_dark.svg#only-dark)

A [certificate profile](certificate_profiles.md) holds the rules. Every request made with the profile is checked against them, and a request that breaks a rule is refused. The profile also sets how many approvals a request needs: none, one or two.

## Before you start

- A CA [connector](connectors.md).
- At least two people who can approve certificates in the organization (see [Roles](roles.md) and [Operators](operators.md)), if you choose **2 approvers**.

## Steps

1. **Create the profile.** In [Certificate Profiles](certificate_profiles.md#creating-a-certificate-profile), click **New Profile**.
2. **Step 1 — CA and product.** Enter a clear **Profile name** (e.g. `Public web – OV`), select the **CA connector**, and choose the product or CA profile.
3. **Step 2 — Issuance rules.** Set:
    - **Certificate type** — e.g. **Server Auth (TLS)**.
    - **Validity (days)** — the longest validity you allow.
    - **Allowed key types** — e.g. only `RSA-3072`, `RSA-4096` and `EC-P256`.
    - **Name rules** — for TLS, the **Allowed domains**; tick **Subdomains** and **Wildcard** only if you allow them.
4. **Step 3 — Approval and access.** Choose **2 approvers** under **Approval**, and the channels under **Available through** (e.g. **UI** and **API**). Check the **Summary**, then click **Create profile**.
5. **Request a certificate.** A requester chooses this profile in [Generate Request](certificate_requests.md#generating-a-new-request). The option shows *needs 2 approvers* and the maximum validity.
6. **First approval.** An approver opens [Approvals](approvals.md) and approves the request. It shows **Approval 1 of 2** and stays pending.
7. **Second approval.** A different approver approves it. The request can now be issued.

!!! note
    The requester can never approve their own request, and the two approvals must come from two different people.

## Check the result

- Try a request for a domain that is not in **Allowed domains**: it is refused with the reason.
- In [Approvals](approvals.md), **Reviewed By** shows who approved the request, and [Audit](audit.md) records each approval.
- Approvers get an email and an in-app notification when a request waits for them.

## Related

- [Certificate Profiles](certificate_profiles.md)
- [Approvals](approvals.md)
- [Check certificates against your security policy](uc_compliance.md) — extra checks with compliance rules.
- [Issue a TLS certificate from your private CA](uc_private_tls.md)
