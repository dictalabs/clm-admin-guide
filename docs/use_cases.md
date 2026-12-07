# Use Cases

The other sections of this guide describe CLM page by page. The use cases here are task-oriented instead. Each one takes a common goal, shows how it works in a flow diagram, and lists the steps across the CLM pages involved, with links to the reference pages for every field.

Each use case page has the same layout:

- **Goal** and **Who** — what you get and who usually does it.
- **When to use this** — the situations it fits.
- **How it works** — a flow diagram.
- **Before you start** — what must already be set up.
- **Steps** — what to do, in order.
- **Check the result** — how to confirm it worked.
- **Related** — the reference pages and other use cases.

## Inventory and visibility

| Use case | What you get |
|---|---|
| [Find every certificate on your network](uc_discover_network.md) | Scan hosts, IP ranges, subnets or a host list for TLS certificates, and keep the list up to date with Auto Discovery. |
| [Import certificates from your CAs](uc_ca_inventory.md) | Pull the certificates EJBCA, DictaLabs CA, DigiCert and GlobalSign have issued, including Root and Sub CA certificates. |
| [Inventory cloud certificates](uc_cloud_inventory.md) | Import certificates from AWS Certificate Manager, Azure Key Vault and GCP Certificate Manager. |
| [Find certificates on servers and in Active Directory](uc_servers_ad.md) | Read certificate files over SSH or from a local path, AD CS issued certificates, and proxy certificates. |

## Issuance and policy

| Use case | What you get |
|---|---|
| [Issue a TLS certificate from your private CA](uc_private_tls.md) | Key, request, approval and issuance from EJBCA, Dictalabs CA or Microsoft CA. |
| [Order a public TLS certificate](uc_public_tls.md) | DigiCert, Sectigo and GlobalSign orders, including GlobalSign domain validation. |
| [Enforce issuance rules and two-person approval](uc_policy_approval.md) | Certificate profiles that limit validity, keys and names, with one or two approvers. |
| [Renew, revoke and rekey certificates](uc_renew_revoke.md) | Lifecycle actions on an issued certificate, with a full history. |

## Automated enrollment

| Use case | What you get |
|---|---|
| [Automate web server certificates with ACME](uc_acme.md) | certbot and other ACME clients order and renew certificates on their own. |
| [Enroll network devices with SCEP](uc_scep.md) | Routers, switches, firewalls and VPN gateways enroll with a challenge password. |
| [Enroll IoT and industrial devices with EST](uc_est.md) | Registered devices with a bootstrap credential, then mTLS renewal inside a renewal window. |
| [Enroll devices with CMP](uc_cmp.md) | CMP clients enroll against a CMP endpoint with a shared secret. |
| [Deliver certificates to Intune-managed devices](uc_intune.md) | Microsoft Intune devices get and renew certificates through SCEP. |

## Monitoring and compliance

| Use case | What you get |
|---|---|
| [Get alerted before certificates expire](uc_expiry_alerts.md) | Email alerts a set number of days before a certificate or CRL expires. |
| [Check certificates against your security policy](uc_compliance.md) | Compliance rules that flag or block weak keys and old algorithms. |
