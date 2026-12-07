# Issue a TLS Certificate from Your Private CA

**Goal:** a TLS server certificate for an internal service, issued by your own CA (EJBCA, Dictalabs CA or Microsoft CA), with the key generated and kept in CLM.

**Who:** an operator who requests certificates, and an approver if the certificate profile needs one.

## When to use this

- Internal web servers, APIs or admin portals that only internal clients trust.
- Services that need a certificate faster or cheaper than a public CA can give.
- You want the private key generated on a crypto source, not on someone's laptop.

## How it works

![Issue a TLS certificate from your private CA](images/uc_private_tls_flow.svg#only-light)
![Issue a TLS certificate from your private CA](images/uc_private_tls_flow_dark.svg#only-dark)

The key pair is created in [Key Management](key_management.md). The certificate request uses that key and a [certificate profile](certificate_profiles.md), which sets the CA, validity, key types, allowed domains and approval. After approval, CLM sends the request to the CA and stores the issued certificate.

## Before you start

- A CA [connector](connectors.md): [EJBCA](connectors.md#example-ejbca-connector), [Dictalabs CA](connectors.md#example-dictalabs-ca-connector) or [Microsoft CA](connectors.md#example-microsoft-ca-connector).
- For EJBCA and Dictalabs CA: a [certificate profile](certificate_profiles.md) with **Certificate type** **Server Auth (TLS)**, your domain under **Allowed domains**, and **UI** under **Available through**. Microsoft CA connectors are used without a certificate profile; the template is set on the connector.
- A [crypto source](crypto_sources.md) to generate the key on.

## Steps

1. **Generate the key.** In [Key Management](key_management.md), create a key pair with a key type the certificate profile allows, e.g. `RSA-3072` or `EC-P256`.
2. **Create the request.** In [Certificate Requests](certificate_requests.md#generating-a-new-request), click **Generate Request** and fill in:
    - **Common Name** — e.g. `portal.example.com`.
    - **Select Key** — the key from step 1.
    - **Target Organization** and the subject fields.
    - **Certificate profile** — the TLS profile. The option shows its approval rule and maximum validity.

    Click **Submit Request**. If the name is outside the profile's allowed domains, or the key type is not allowed, the request is refused with the reason.
3. **Approve the request.** If the profile needs approval, an approver opens [Approvals](approvals.md), checks the request, and approves it. The requester can't approve their own request.
4. **Issue the certificate.** In [Certificates](certificates.md#issuing-a-certificate), click **Issue Certificate**, select the approved request and the **Certificate Purpose**. The CA from the profile is shown. Click **Issue Certificate**.
5. **Install it.** Open the certificate with **View**, then use **Download Certificate** and **Download Chain**, and install them on the server.

## Check the result

- The certificate is listed in [Certificates](certificates.md) with status active, the right issuer and the expiry date.
- The request shows as issued in [Certificate Requests](certificate_requests.md), and [Audit](audit.md) records who requested, approved and issued it.
- Connect to the service with a browser or `openssl s_client -connect portal.example.com:443` and check that it presents the new certificate.

## Related

- [Certificate Profiles](certificate_profiles.md)
- [Enforce issuance rules and two-person approval](uc_policy_approval.md)
- [Renew, revoke and rekey certificates](uc_renew_revoke.md)
- [Automate web server certificates with ACME](uc_acme.md) — to let the server request and renew its own certificate.
