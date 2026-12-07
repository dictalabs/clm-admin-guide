# Certificate Profiles

A **certificate profile** decides what a CA issues and how a request is approved. A [CA connector](connectors.md) only holds the CA account (URL and credentials). Everything about the certificate itself lives on the profile: the CA product, validity, key types, allowed domains or subject names, approval, and which channels may use it.

One CA connector can have many profiles. For example, one DigiCert connector can have a profile for public OV web certificates and another for EV certificates. You don't need a new connector for each product.

Profiles are supported for **DigiCert CertCentral**, **GlobalSign**, **Sectigo Certificate Manager**, **EJBCA**, and **Dictalabs CA** connectors. Microsoft CA connectors are used without a profile.

!!! important "Profiles are required once they exist"
    Once your organization has a certificate profile, every certificate request must name one. The rules are enforced on the server, so a request that breaks a profile rule is refused, even through the API.

## Accessing Certificate Profiles

From the sidebar, select **Certificate Profiles**.

![Certificate Profiles page overview](images/certificate_profiles_page_overview.png)

### Certificate Profiles overview

Summary cards show:

- **Total Profiles** — profiles in this organization.
- **Active** — profiles that can be requested.
- **Disabled** — profiles that are kept for history but can't be requested.
- **Requests** — requests made under the profiles shown.

### Search and filter

- **Search profiles** — by name.
- **Status** — Active or Disabled.
- **Clear All** — resets all filters.

### Profiles list

| Column | Description |
|---|---|
| Profile | Profile name, with its validity and allowed key types. |
| CA connector | The [connector](connectors.md) the profile issues through, and its CA type. |
| Product / domains | The CA product and the allowed domains. |
| Approval | **None**, **1 approver**, or **2 approvers**. |
| Used by | The channels that can use the profile: **UI**, **API**, **ACME**, **EST**, **SCEP**, **CMP**. |
| Requests | Number of requests made under this profile. |
| Status | Active or Disabled. |
| Actions | **Edit**, **Disable**/**Enable**, or **Delete**. |

![Certificate profile row actions](images/certificate_profile_row_actions.png)

A **How it works** panel at the bottom of the page summarizes the model: add the CA connector once, create one profile per product and policy, and every request names a profile.

## Creating a certificate profile

Click **New Profile** (top right). The form is a wizard with three steps. Use **Next** and **Back** to move between steps.

### Step 1 — CA and product

![New certificate profile — step 1](images/create_certificate_profile_step1.png)

- **Profile name*** — e.g. `Public web – OV`.
- **Description**
- **CA connector*** — the CA connector you already added. Only active connectors are listed.

After you choose the connector, the step shows fields for that CA. The choices are read live from the CA account and checked again when you save:

| CA | Fields |
|---|---|
| **DigiCert CertCentral** | **DigiCert product**, **DigiCert organization ID** (required for OV and EV products), and **DigiCert division** (orders from this profile are placed in this division; default is the account default). |
| **GlobalSign** (MSSL) | **GlobalSign product** and **MSSL profile** — an approved MSSL profile of the GlobalSign account. Orders from this profile are placed under it. |
| **GlobalSign** (ServerSSL) | **GlobalSign product** (DV, OV or EV). DV products add **Domain validation method**: **DNS TXT record** or **HTTP file**. OV and EV products add the **Organisation** details sent with every order. EV products also add the **Extended validation** details (business category, registration number, jurisdiction) and the **Requestor**, **Approver** and **Authorised signer** contacts. |
| **GlobalSign** (Atlas) | No product. The Atlas account's validation policy decides what a certificate may contain. CLM reads the policy and shows it as **Atlas account policy**. Validity, key types and hash in step 2 must fit it. |
| **Sectigo Certificate Manager** | **Sectigo certificate type** and **Sectigo organization**, as Sectigo lists them for the account. |
| **EJBCA** | **EJBCA certificate authority**, **End entity profile**, and **Certificate profile**, as EJBCA reports them for the connector. |
| **Dictalabs CA** | **DictaLabs CA certificate profile**. The **Issuing CA** is set by that profile. If the DictaLabs CA profile is inactive on the CA, choose an active one to keep issuing. |

![GlobalSign ServerSSL DV profile — step 1](images/certificate_profile_globalsign_serverssl.png)

!!! note
    GlobalSign OV/EV contact details are personal data. They're used only for GlobalSign's vetting of orders placed from this profile.

### Step 2 — Issuance rules

![New certificate profile — step 2](images/create_certificate_profile_step2.png)

- **Certificate type** — **Server Auth (TLS)**, **Client Auth**, **Email (S/MIME)**, **Code Signing**, or **Document Signing**. DigiCert, GlobalSign and Sectigo profiles issue TLS server certificates only. On Dictalabs CA, the type is set by the CA profile. On EJBCA, it must match what the EJBCA certificate profile issues.
- **Validity (days)*** — the limit depends on the CA and product:
    - **DigiCert** — up to 199 days.
    - **GlobalSign** — the product's allowed periods. Some products accept only fixed periods. The hint under the field shows the allowed values.
    - **Sectigo** — only the periods the certificate type allows.
    - **EJBCA** — applies only if the EJBCA certificate profile allows a validity override. Otherwise, EJBCA's own validity is used.
    - **Dictalabs CA** — set by the CA profile.
- **Signature hash** — shown where the CA lets you choose it. Otherwise, it's set by the CA product or profile.
- **Allowed key types*** — at least one of `RSA-2048`, `RSA-3072`, `RSA-4096`, `EC-P256`, `EC-P384`. EJBCA and Dictalabs CA profiles may also offer post-quantum `ML-DSA` key types. The CA's own certificate profile must also allow the key type, or the CA refuses the request.
- **Name rules** — what a certificate may name depends on the certificate type:
    - **Server Auth (TLS):** **Allowed domains**. Add each domain, e.g. `example.com` (no wildcard and no IP address). Tick **Subdomains** to allow names under it, and **Wildcard** to allow `*.` names. A wildcard needs **Subdomains** too.
    - **Email (S/MIME):** **Allowed email domains**, one per line. Every email address in the request must use one of these domains.
    - **Client Auth**, **Code Signing**, **Document Signing:** **Allowed Organizations (O)** and optionally **Allowed OUs**, one per line. The request's Organization (and OU, if listed) must match. The common name is free, so these profiles need at least one approver when they're available through the UI or API.

    Name rules are required when the profile is available through **UI** or **API**. A protocol-only profile for device certificates can have none.

### Step 3 — Approval and access

![New certificate profile — step 3](images/create_certificate_profile_step3.png)

- **Approval** — **No approval**, **1 approver**, or **2 approvers**. The requester can never approve their own request, and two approvals must come from two different people. See [Approvals](approvals.md).
- **Available through** — the channels that may use this profile:
    - **UI** and **API** — CLM's own request pages ([Certificate Requests](certificate_requests.md)) and the API.
    - **ACME**, **EST**, **SCEP**, **CMP** — the enrollment [protocols](scep_server.md). Only EJBCA and Dictalabs CA profiles can be used by protocols. DigiCert, GlobalSign and Sectigo profiles are available through UI and API only.
- **Enabled** — a disabled profile can't be requested.
- **Summary** — a one-line summary of the profile to check before saving.

Click **Create profile** to save.

## Editing, disabling and deleting a profile

Open the row's **⋮** menu:

- **Edit** — opens the same three-step wizard. Click **Save changes** on step 3.
- **Disable** / **Enable** — a disabled profile is kept for history but can't be used for new requests.
- **Delete** — removes the profile. Certificates already issued are kept, but new requests can no longer use it.

## Where profiles are used

- **[Certificate Requests](certificate_requests.md)** — when the target organization issues through certificate profiles, **Generate Request** asks for a **Certificate profile**.
- **[SCEP](scep_server.md)**, **[ACME](acme_server.md)**, **[EST](est_server.md)**, **[CMP](cmp_server.md)** — each protocol profile needs a **Certificate profile**. The stricter of the two sets of rules applies.
- **[Discovery](discovery_ca_inventory.md)** — CA inventory discovery can map a CA or product to a certificate profile, so that imported certificates renew under that profile.
- **[Connectors](connectors.md)** — the connector's edit form shows how many profiles use it, with a link to this page.

## Permissions required

Certificate profiles are governed by the **Certificate Profiles** module permissions (see [Roles](roles.md)):

- **View** — see profiles, and choose them in requests, protocol profiles and discovery mappings.
- **Manage** — create, edit, disable, and delete profiles.
