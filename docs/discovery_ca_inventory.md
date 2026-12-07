# CA Inventory Discovery

**CA Inventory Discovery** imports the certificates that a certificate authority has already issued, so they can be tracked in CLM. It reads them through a CA [connector](connectors.md) you already added. No network scan is needed.

There are four CA inventory sources:

- [EJBCA](#ejbca-inventory-discovery)
- [DictaLabs CA](#dictalabs-ca-inventory-discovery)
- [DigiCert](#digicert-inventory-discovery)
- [GlobalSign](#globalsign-inventory-discovery) (GCC MSSL, GCC ServerSSL, or Atlas)

To open one, select **Discovery Profiles** in the sidebar, click **New discovery profile**, and choose the source under **Certificate authority**.

![New discovery profile — choose a source](images/discovery_new_profile_picker.png)

Each form has an on-screen **Help** panel, a **Discover** button to run the task now, and an **Auto Discovery** toggle to run it on a schedule. Certificates found are imported into [Certificates](certificates.md) tagged `DISCOVERY IMPORT`, and each run is logged in [Audit → Discovery Logs](audit.md#discovery-logs). CA certificates (Root CA and Sub CA) are imported too, and are marked with a **Root CA** or **Sub CA** badge in Certificates.

!!! tip "Map to a certificate profile"
    In each form, you can map a CA (EJBCA, DictaLabs CA) or a product (DigiCert, GlobalSign) to a [certificate profile](certificate_profiles.md). Certificates imported from that CA or product then renew under that profile.

## EJBCA Inventory Discovery

Imports the unexpired certificates of chosen EJBCA issuing CAs.

![EJBCA Inventory Discovery](images/discovery_ejbca_form.png)

- **Task name***
- **CA connector*** — an [EJBCA connector](connectors.md#example-ejbca-connector).
- **Issuing CAs*** — the EJBCA CAs to read, or **All CAs**. You can map each CA to a certificate profile.
- **Auto Discovery**

The task uses the connector's RA certificate over verified TLS. Nothing secret is copied into the task.

## DictaLabs CA Inventory Discovery

Imports the certificates issued by the DictaLabs CA.

![DictaLabs CA Inventory Discovery](images/discovery_dictalabs_ca_form.png)

- **Task name***
- **CA connector*** — a Dictalabs CA connector.
- **Issuing CAs** — leave empty to read all of them. You can map each CA to a certificate profile.
- **Certificate status*** — any of **Active**, **Revoked**, **Expired**.
- **Auto Discovery**

The task uses the connector's API key, which needs `cert.view` permission on the CA. The key is never copied into the task.

## DigiCert Inventory Discovery

Imports the certificates ordered in DigiCert CertCentral.

![DigiCert Inventory Discovery](images/discovery_digicert_form.png)

- **Task name***
- **DigiCert connector*** — a [DigiCert CertCentral connector](connectors.md#example-digicert-certcentral-connector).
- **Divisions** — leave empty to read all divisions.
- **Products** — leave empty to read all products. You can map each product to a certificate profile.
- **Order status*** — any of **Issued**, **Expired**, **Revoked**.
- **Auto Discovery**

Only orders that have a certificate are imported. Requester and contact details from DigiCert orders aren't stored. The task uses the connector's stored API key.

## GlobalSign Inventory Discovery

Imports the certificates ordered in GlobalSign through a GCC MSSL, GCC ServerSSL, or Atlas connector.

![GlobalSign Inventory Discovery](images/discovery_globalsign_form.png)

- **Task name***
- **GlobalSign connector*** — a [GlobalSign connector](connectors.md#example-globalsign-connector).
- **Products** — leave as **All products** to read all of them. You can map each product to a certificate profile.
- **Look back (days)*** — only orders placed within this period are read (e.g. the last 825 days).
- **Order status*** — any of **Issued**, **Expired**, **Revoked**.
- **Auto Discovery**

!!! note
    GlobalSign only answers API calls from allowlisted IP addresses. The CLM server's public IP must be on the GlobalSign account's allowlist.

## How it works

![How CA Inventory Discovery connects](images/discovery_ca_inventory_flow.svg#only-light)
![How CA Inventory Discovery connects](images/discovery_ca_inventory_flow_dark.svg#only-dark)

1. CLM signs in to the CA with the credentials stored on the selected connector.
2. It lists the certificates or orders that match the task's filters (issuing CAs, divisions, products, status, look-back period).
3. Each certificate is imported into [Certificates](certificates.md). If its CA or product is mapped to a certificate profile, it renews under that profile.

## Permissions required

Two different permissions matter here, and both have to be right for a task to bring certificates into CLM:

**1. The CLM role permissions — let a user work with the task in the UI** (see [Roles](roles.md)):

- **Modify Discovery** — create, run, or delete a CA inventory task.
- **View Connectors** — choose the CA connector.
- **View Certificate Profiles** — map a CA or product to a certificate profile.

**2. The CA account's own permissions — let CLM read the certificates.** The connector's account must be allowed to list certificates or orders on the CA. For example, a DictaLabs CA API key needs `cert.view`. An account without read access returns an error or nothing, not the certificates.
