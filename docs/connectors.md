# Connectors

**Connectors** are the integrations CLM uses to talk to the outside world: certificate authorities, mail servers, crypto engines, directories, and more. Certificate requests, crypto sources, and protocol profiles are all built on top of a connector.

A **CA connector** only holds the CA account: its URL and credentials. What the CA issues (product, validity, key types, allowed domains and approval) is set on [Certificate Profiles](certificate_profiles.md). One CA connector can serve many certificate profiles, so you only need one connector per CA account.

## Accessing Connectors

From the sidebar, select **Connectors**.

![Connectors page overview](images/connectors_page_overview.png)

### Connectors overview

Summary cards show **Total Organizations**, **Total Connectors**, and **Active** connector count.

### Search and filter

- **Search connectors** — by name or description.
- **Organization**, **Connector Type**, **Status** — narrow the list.
- **Clear All** — resets all filters.

### Connectors list

| Column | Description |
|---|---|
| Connector | Name of the connector. |
| Organization | Owning organization. |
| Type | Connector type (see below). |
| Status | Active or Inactive. |
| Created | Creation timestamp. |
| Actions | **Edit** or **Delete** from the row's **⋮** menu. |

## Creating a new connector

1. Click **Add Connector** (top right).
2. Fill in the base fields:

    ![Add Connector form](images/create_connector_form.png)

    - **Connector Type*** — select from the list below.
    - **Connector Name***
    - **Organization*** — the organization that owns this connector.
    - **Compliance Profiles** — *(CA connectors only)* optionally attach a [compliance profile](compliance_profiles.md) to certificates issued through this connector.
    - **Require Approval** — *(CA connectors only)* if enabled, requests issued through this connector need an approval before they're sent for signing (see [Approvals](approvals.md)).
    - **Description**
    - **Status** — Active or Inactive.

3. Choosing a **Connector Type** shows a type-specific **Configuration** section. The available types are:

    ![Connector type options](images/connector_types_list.png)

    - SMTP Server
    - Crypto Engine
    - EJBCA
    - Microsoft CA
    - Dictalabs CA
    - DigiCert CertCentral
    - Sectigo Certificate Manager
    - GlobalSign
    - Microsoft Intune
    - Active Directory / LDAP
    - SYSLOG
    - Single Sign-On

    Most connector types have a **Test Connection** button, so you can check the credentials before saving.

4. Click **Create Connector** to save.

After you create a CA connector, CLM shows a message: *"&lt;name&gt; is ready. Create a certificate profile to set what it issues."* Click **Create a certificate profile** to go to [Certificate Profiles](certificate_profiles.md).

!!! note "Issuance settings are on certificate profiles"
    For EJBCA, Dictalabs CA, DigiCert, Sectigo and GlobalSign connectors, the **Configuration** section starts with the note **Issuance settings are on certificate profiles** and an **Open certificate profiles** link. When you edit the connector, it also shows how many profiles use it. Secrets (passwords, API keys, private keys) are stored encrypted and are never shown again after saving.

### Example: SMTP Server connector

Used to send outbound email (password resets, alerts, notifications).

![SMTP connector configuration](images/connector_smtp.png)

- **Authentication Type*** (e.g. Basic — Username & Password)
- **SMTP Server*** (host)
- **Port***
- **Username***
- **Password***

### Example: EJBCA connector

Connects CLM to an EJBCA certificate authority. The EJBCA end entity profile and certificate profile are now chosen on each [certificate profile](certificate_profiles.md), not on the connector.

![EJBCA connector configuration](images/connector_details.png)

- **CA URL***
- **TLS trust anchor (CA certificate)*** — the PEM of the CA that issued EJBCA's TLS certificate (usually ManagementCA). Get its fingerprint from the EJBCA host and confirm it with a second person before saving. CLM doesn't connect to EJBCA without it.
- **PFX File*** — client authentication certificate for the EJBCA API.
- **PFX Password***

### Example: Microsoft CA connector

Connects CLM to a Microsoft Certificate Authority through a middleware service. Microsoft CA connectors are used without a certificate profile, so the template is still set here.

![Microsoft CA connector configuration](images/connector_microsoft_ca.png)

- **Middleware URL***
- **TLS trust anchor (CA certificate)*** — the PEM of the CA that issued the Microsoft CA API's TLS certificate. Get its fingerprint from the Microsoft CA host and confirm it with a second person before saving. CLM doesn't connect to the Microsoft CA without it.
- **Request Mode***
- **Template Name***
- **API Key**
- **Port**
- **Save Certificate** (toggle)

### Example: Dictalabs CA connector

Connects CLM to a Dictalabs CA.

![Dictalabs CA connector configuration](images/connector_dictalabs_ca.png)

- **Base URL***
- **API Key***

### Example: DigiCert CertCentral connector

Connects CLM to a DigiCert CertCentral account for public TLS certificates.

![DigiCert connector configuration](images/connector_digicert.png)

- **CertCentral instance*** — **US (digicert.com)** or **Europe (digicert.eu)**.
- **API Key*** — a CertCentral API key with the **Orders** permission.
- **Revoke without DigiCert approval** — only works with an administrator API key. When off, a DigiCert administrator must approve each revocation.

### Example: Sectigo Certificate Manager connector

Connects CLM to Sectigo Certificate Manager to issue, renew and revoke public TLS certificates.

![Sectigo connector configuration](images/connector_sectigo.png)

- **Sectigo instance*** — the Sectigo environment your account is on: **Enterprise** (`admin.enterprise.sectigo.com`), **Hard** (`admin.hard.sectigo.com`), or **EU** (`admin.eu.sectigo.com`). It can't be changed once the connector has certificates or pending orders.
- **API client ID*** — the client ID of an API client created in Sectigo Certificate Manager.
- **API client secret***

The Sectigo certificate type, organization and validity are chosen on each [certificate profile](certificate_profiles.md).

### Example: GlobalSign connector

Connects CLM to a GlobalSign account. Choose the API your account uses with **GlobalSign API type***:

- **MSSL (Managed SSL)** — your organization and domains are vetted once in GlobalSign Certificate Center.
- **ServerSSL** — every order is validated on its own (DV, OV or EV).
- **Atlas (HVCA)** — GlobalSign's REST platform. Each domain is validated once, and the account's validation policy decides what a certificate may contain.

The API type can't be changed once the connector has certificates or pending orders.

!!! note
    GlobalSign only accepts API calls from IP addresses on your account's allowlist. Ask GlobalSign to allowlist the CLM server's public IP.

**MSSL and ServerSSL**

![GlobalSign MSSL connector configuration](images/connector_globalsign.png)

- **GlobalSign environment*** — **Production** or **Test**. These are separate GlobalSign systems. Once the connector has certificates or pending orders, the environment can't be changed; create a new connector instead.
- **API username***, **API password*** — the GCC API account.
- **Order contact first name***, **last name***, **phone***, **email*** — GlobalSign requires an order contact on every order.

![GlobalSign ServerSSL connector configuration](images/connector_globalsign_serverssl.png)

**Atlas (HVCA)**

Atlas has a single GlobalSign host (test accounts use the same host), so there is no environment to choose. CLM signs in with the API key and secret over mutual TLS.

![GlobalSign Atlas connector configuration](images/connector_globalsign_atlas.png)

- **API key*** — 16 hexadecimal characters, from your Atlas API credentials.
- **API secret*** — 40 hexadecimal characters.
- **mTLS certificate (PEM)*** — the client certificate GlobalSign issued for your Atlas account. Paste it or use **Load from file**.
- **mTLS private key (PEM)*** — the private key of that certificate. It's never written to disk unencrypted.
- **mTLS private key passphrase** — only needed if the private key is encrypted.

**Atlas domain claims**

GlobalSign Atlas only issues certificates for names under a verified domain claim. After you save an Atlas connector, edit it to manage its **Domain claims**:

![GlobalSign Atlas domain claims](images/connector_globalsign_atlas_domain_claims.png)

1. Enter the **Domain** and click **Add domain**.
2. Open the claim (**Details**) and publish its token as a **DNS TXT record** or an **HTTP file**. The token is valid for 30 days. GlobalSign doesn't follow redirects, so serve the HTTP file directly at the address shown.
3. Choose **Verify by** (DNS TXT record or HTTP file) and click **Verify**. The claim shows **Verified** or **Pending**.

Use **Get new token** if the token has expired, **Refresh domain claims** to reload the list, and **Delete** to remove a claim. After a claim is deleted, certificates can't be issued for that domain until it's claimed and verified again.

### Example: Crypto Engine connector

Connects CLM to a crypto engine service, the backend that performs key generation and signing for a [Crypto Source](crypto_sources.md). If you're evaluating CLM without an external HSM or cloud KMS, this is the connector you need first: a software-backed crypto source still needs a Crypto Engine connector in front of it.

![Crypto Engine connector configuration](images/connector_crypto_engine.png)

- **URL*** — the crypto engine service's endpoint.
- **Client ID***
- **Client Secret***

Use **Test Connection** to confirm CLM can reach the crypto engine before saving. Once this connector exists, it becomes available in the **Connectors** dropdown on [Crypto Sources](crypto_sources.md) → **Add Crypto Source**.

### Example: SYSLOG connector

Forwards CLM's logs to a syslog server or SIEM. Logs are forwarded per organization: each SYSLOG connector receives only its own organization's logs. To forward logs for several organizations, create one SYSLOG connector in each.

![SYSLOG connector configuration](images/connector_syslog.png)

- **Server URL*** — the syslog server's host name or IP address (without a scheme or port).
- **Port***
- **Transport*** — **UDP** or **TCP**.
- **Forward access log** — also send the HTTP access log (one line per request).

After the connector is saved, open it with **Edit** and use **Test Connection** to send a test message from the CLM server.

The remaining connector types (Microsoft Intune, Active Directory/LDAP, Single Sign-On) follow the same pattern: pick the type, fill in its configuration section, and test the connection before saving.
