# Order a Public TLS Certificate

**Goal:** a publicly trusted TLS certificate from DigiCert, Sectigo or GlobalSign, ordered and collected through CLM, with the same request and approval steps as your private certificates.

**Who:** an operator who requests certificates, an approver, and someone who can add DNS records or web files for domain validation.

## When to use this

- Public websites, customer portals and APIs that browsers and outside clients must trust.
- You want one place to order, track and renew certificates from several public CAs.

## How it works

![Order a public TLS certificate](images/uc_public_tls_flow.svg#only-light)
![Order a public TLS certificate](images/uc_public_tls_flow_dark.svg#only-dark)

The CA connector holds the CA account. The [certificate profile](certificate_profiles.md) selects the CA product (for example DV, OV or EV), validity and allowed domains. CLM places the order with the CA. If the CA must validate the domain, CLM shows what to publish, then collects the certificate once it is issued.

## Before you start

- A CA [connector](connectors.md): [DigiCert CertCentral](connectors.md#example-digicert-certcentral-connector), [Sectigo Certificate Manager](connectors.md#example-sectigo-certificate-manager-connector) or [GlobalSign](connectors.md#example-globalsign-connector).
- For GlobalSign: the CLM server's public IP is on the GlobalSign account's allowlist.
- A [certificate profile](certificate_profiles.md) for the CA product, with your domains under **Allowed domains** and **UI** under **Available through**. For DigiCert OV and EV products, the profile needs the **DigiCert organization ID**. For GlobalSign OV and EV, it needs the organisation details.
- The domain is ready for validation:
    - **GlobalSign MSSL** — the organisation and domains are vetted in GlobalSign Certificate Center.
    - **GlobalSign Atlas** — the domain has a **Verified** [domain claim](connectors.md#example-globalsign-connector) on the connector.
    - **GlobalSign ServerSSL** — each order is validated on its own; CLM shows the steps (see step 4).
    - **DigiCert** and **Sectigo** — the organisation and domains are validated in the CA account, as the CA requires.
- A key pair in [Key Management](key_management.md) with a key type the profile allows.

!!! note
    DigiCert, GlobalSign and Sectigo profiles issue TLS server certificates only, and are available through **UI** and **API** only, not through the enrollment protocols. DigiCert certificates are valid for up to 199 days.

## Steps

1. **Create the request.** In [Certificate Requests](certificate_requests.md#generating-a-new-request), click **Generate Request**. Enter the **Common Name** (e.g. `www.example.com`), select the key, the **Target Organization**, and the public CA's **Certificate profile**. Click **Submit Request**.
2. **Approve the request**, if the profile needs it, in [Approvals](approvals.md).
3. **Place the order.** In [Certificates](certificates.md#issuing-a-certificate), click **Issue Certificate** and select the approved request. CLM sends the order to the CA.
4. **Complete domain validation**, if the CA asks for it. For GlobalSign ServerSSL orders, open the request with **View** in [Certificate Requests](certificate_requests.md#globalsign-serverssl-orders):
    - **DV** — publish the **Value** as a DNS TXT record or an HTTP file (`/.well-known/pki-validation/gsdv.txt`), choose where you published it, and click **Verify**.
    - **OV** and **EV** — click **Check domain status**, then **Verify by DNS** or **Verify by HTTP** for each name that is not yet verified.
5. **Collect the certificate.** Once the CA issues it, CLM collects it and adds it to [Certificates](certificates.md). Download the certificate and chain from its detail page.

!!! tip
    A new DNS record can take some time to be visible everywhere. If GlobalSign can't find the value yet, CLM keeps checking until the value expires (30 days).

## Check the result

- The certificate is listed in [Certificates](certificates.md) with the public CA as issuer.
- The order is also visible in the CA's own portal.
- A browser shows the site as trusted, with no certificate warning.

## Related

- [Connectors](connectors.md) — DigiCert, Sectigo and GlobalSign settings, and GlobalSign Atlas domain claims.
- [Certificate Profiles](certificate_profiles.md) — product, validity and validation method per CA.
- [Import certificates from your CAs](uc_ca_inventory.md) — bring in the certificates you ordered before CLM.
- [Renew, revoke and rekey certificates](uc_renew_revoke.md)
