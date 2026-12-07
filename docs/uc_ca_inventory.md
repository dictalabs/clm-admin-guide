# Import Certificates from Your CAs

**Goal:** every certificate your certificate authorities have issued, imported into CLM, including Root and Sub CA certificates, and ready to renew under the right certificate profile.

**Who:** a CLM administrator who manages the CA connectors.

## When to use this

- You already issue certificates from EJBCA, DictaLabs CA, DigiCert or GlobalSign and want them all in one list.
- A network scan can't find certificates that aren't served on a port, such as client or device certificates.
- You want certificates issued before CLM to renew through CLM.

## How it works

![Import certificates from your CAs](images/uc_ca_inventory_flow.svg#only-light)
![Import certificates from your CAs](images/uc_ca_inventory_flow_dark.svg#only-dark)

CLM asks the CA, through its connector, for the certificates it has issued. CA certificates are marked with a **Root CA** or **Sub CA** badge. When you map the CA or product to a certificate profile, imported certificates renew under that profile.

## Before you start

- A working [connector](connectors.md) for the CA: EJBCA, Dictalabs CA, DigiCert CertCentral or GlobalSign.
- Optional: a [certificate profile](certificate_profiles.md) for the CA, if imported certificates should renew through CLM.

## Steps

1. From the sidebar, select **Discovery Profiles**, click **New discovery profile**, and choose your CA under **Certificate authority**.
2. Select the CA connector and fill in the CA-specific fields. See [CA Inventory Discovery](discovery_ca_inventory.md) for each CA:
    - [EJBCA](discovery_ca_inventory.md#ejbca-inventory-discovery)
    - [DictaLabs CA](discovery_ca_inventory.md#dictalabs-ca-inventory-discovery)
    - [DigiCert](discovery_ca_inventory.md#digicert-inventory-discovery)
    - [GlobalSign](discovery_ca_inventory.md#globalsign-inventory-discovery)
3. Map the CA or product to a certificate profile, so the imported certificates renew under it.
4. Turn on **Auto Discovery** to keep importing certificates the CA issues outside CLM.
5. Run the discovery.

## Check the result

- In [Certificates](certificates.md), use the **Certificate Role** filter to see end-entity, Root CA and Sub CA certificates separately.
- Open a certificate with **View** to check its issuer and validity.
- [Audit → Discovery Logs](audit.md) shows each run and how many certificates it imported.

## Related

- [CA Inventory Discovery](discovery_ca_inventory.md)
- [Certificate Profiles](certificate_profiles.md)
- [Renew, revoke and rekey certificates](uc_renew_revoke.md)
