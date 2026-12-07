# Certificate Requests

**Certificate Requests** tracks certificate signing requests (CSRs) from creation through approval and issuance.

## Accessing Certificate Requests

From the sidebar, select **Certificate Requests**.

![Certificate Requests page overview](images/certificate_requests_page_overview.png)

### Certificate Requests overview

Summary cards show **Total Organizations**, **Total Requests**, and **Pending Approval**.

### Search and filter

- **Search requests** — by name, request number, or submitter.
- **Organization**, **Status**, **Source** — narrow the list. **Source** shows where a request came from, e.g. the UI, the API, or a protocol such as SCEP.
- **Clear All** — resets all filters.

### Certificate Requests list

| Column | Description |
|---|---|
| Name | The request's common name. |
| Organization | Owning organization. |
| Key | The associated [key](key_management.md), truncated. |
| Status | e.g. Pending, Approved, Issued. |
| Protocol | How the request was created — e.g. `EST` / `ACME` (Automated) for protocol-driven requests, or `Manual` for ones created directly in this screen. |
| Creation Date | When the request was submitted. |
| Actions | Row-level actions. |

## Generating a new request

1. Click **Generate Request** (top right).
2. Fill in the form:

    ![Generate Certificate Request form](images/generate_certificate_request_form.png)

    - **Common Name*** — e.g. `example.com`.
    - **Select Key*** — the key pair this request is for.
    - **Target Organization***
    - **Organization**, **Organizational Unit**, **City**, **State**, **Country** — standard X.500 subject fields for the certificate.
    - **Certificate profile*** — shown when the target organization issues through [certificate profiles](certificate_profiles.md). Each option shows the profile's approval rule (e.g. *needs 1 approver*) and maximum validity. The profile decides the CA product, the rules the request must follow, and how many approvals it needs. If no profile is available through the UI channel, ask an administrator to allow **UI** on a profile.
    - **Requires Approval** — if enabled, the request must go through the [Approvals](approvals.md) workflow before it can be issued.

3. Click **Submit Request** to save.

## Importing an existing CSR

If a CSR was generated outside CLM, you can import it instead:

1. Click **Import CSR** (top right).
2. Fill in the form:

    ![Import CSR form](images/import_csr_form.png)

    - **Target Organization***
    - **Upload CSR** — upload a `.csr`, `.pem`, or `.der` file, **or**
    - **CSR Content** — paste the PEM-encoded CSR text directly.
    - **Requires Approval** — same behavior as above.

3. Click **Import CSR** to save.

Once a request is Approved (or doesn't require approval) it can be turned into an issued certificate from [Certificates](certificates.md) → **Issue Certificate**.

## GlobalSign ServerSSL orders

Public CAs such as GlobalSign may need extra steps before they issue. While a GlobalSign ServerSSL order is waiting at the CA, open the request with **View** to see what to do:

- **DV orders — Domain validation.** CLM shows the **Value** to publish, the **Method** (DNS TXT record or HTTP file, as set on the [certificate profile](certificate_profiles.md)) and where to publish it:
    - **DNS TXT record:** add a TXT record with this value at one of the listed names.
    - **HTTP file:** create a file with this content at one of the listed URLs (`/.well-known/pki-validation/gsdv.txt`).

    Choose where you published the value and click **Verify**. Once GlobalSign finds it, the certificate is issued and CLM collects it. If GlobalSign can't find it yet, CLM keeps checking until the value expires (it's valid for 30 days). A new DNS record can take some time to be visible everywhere. The same dialog opens in [Certificates](certificates.md) when a DV certificate is issued or renewed.

- **OV and EV orders — GlobalSign domain status.** Click **Check domain status** to see which names GlobalSign has verified. Use **Verify by DNS** or **Verify by HTTP** to ask GlobalSign to verify a name, and **Refresh** to reload the status.
