# Certificates

**Certificates** is where issued certificates are viewed, issued, imported, renewed, and revoked across your PKI infrastructure. The sidebar label is **Certificates**; the page itself still shows "Certificate Management" as its on-screen heading.

## Accessing Certificates

From the sidebar, select **Certificates**.

![Certificates page overview](images/certificates_page_overview.png)

### Certificates overview

Summary cards show **Total Organizations**, **Total Certificates**, **Active Certificates**, and **Need Attention** (expiring, expired, or revoked).

### Search and filter

- **Search certificates** — by name, issuer, or serial number.
- **Organization**, **Status**, **Certificate Purpose**, **Protocol** — narrow the list.
- **Certificate Role** — show **End-entity** certificates, **CA certificates (Root + Sub)**, only **Root CA**, or only **Sub CA** certificates.

    ![Certificate Role filter](images/certificates_role_filter.png)
- **Clear All** — resets all filters.

### Certificates list

| Column | Description |
|---|---|
| Certificates | Common name and the issuer ("by …"). CA certificates also show a **Root CA** or **Sub CA** badge. |
| Purpose | One or more purpose tags, e.g. `Server`, `OCSP Signing`, `Digital Signature`, `Server Auth`. |
| Status | e.g. `VALID`. |
| Expiry | Expiry date/time, plus days remaining. |
| Protocol | How the certificate was created — `MANUAL`, `EST`, `ACME`, `SCEP`, `CMP`, or `DISCOVERY IMPORT` (found by a [Discovery](discovery.md) scan). |
| Actions | **View** or **Delete** from the row's **⋮** menu. |

CA certificates are imported by [Discovery](discovery.md) along with the certificates they issued (for example through [CA Inventory Discovery](discovery_ca_inventory.md)). Filter by **Certificate Role** to see them:

![Root CA and Sub CA badges](images/certificates_ca_badges.png)

## Issuing a certificate

1. Click **Issue Certificate** (top right, also available as a Dashboard Quick Action).
2. Fill in the form:

    ![Issue Certificate form](images/issue_certificate_form.png)

    - **Certificate Request*** — the approved [certificate request](certificate_requests.md) to issue against.
    - **Certificate Purpose***
    - **Certificate Authority*** — which CA (via a [connector](connectors.md)) issues the certificate. If the request was made with a [certificate profile](certificate_profiles.md), the profile's CA is shown.

3. Click **Issue Certificate** to save.

## Importing a certificate

Click **Import Certificate** (top right) to upload an existing certificate file directly — this opens your browser's file picker rather than a form, so have the certificate file ready before clicking.

## Viewing and managing a certificate

![Certificate row actions](images/certificate_row_actions.png)

Open the row's **⋮** menu and choose **View** to see the certificate's full detail page:

![Certificate detail page](images/certificate_detail_page.png)

- **Certificate Information** — organization, common name, SANs, serial number, issuer, status, request ID.
- **Validity & Technical** — valid-from/valid-until dates, key size, algorithm, certificate purpose, certificate type.
- **Management** — protocol and auto-renewal status.
- **Actions**:
    - **Download Certificate**
    - **Download Chain**
    - **Renew Certificate**
    - **Revoke Certificate**
    - **Rekey (new key, same expiry)** — *GlobalSign Atlas certificates only.* Paste or load a CSR with a **new** key (the current key is refused). GlobalSign Atlas issues a new certificate with the same fields and the same expiry date, and the current certificate stays valid. Only the CSR's public key is used.
    - **Certificate History** — a chronological log of everything that's happened to this certificate (issuance, renewals, revocation).
- **Compliance** — how the certificate scores against your active [Compliance Profile](compliance_profiles.md).
- **Certificate Thumbprint**

!!! tip
    Renew and revoke actions live on this detail page, not on the list row — open **View** first.
