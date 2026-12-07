# Inventory Cloud Certificates

**Goal:** the certificates held in AWS Certificate Manager, Azure Key Vault and GCP Certificate Manager, listed in CLM next to all your other certificates.

**Who:** a CLM administrator, with help from the cloud team for the read-only credentials.

## When to use this

- Your load balancers, CDNs or applications use certificates stored in a cloud provider.
- You want to track the expiry of cloud certificates in the same place as the rest.

## How it works

![Inventory cloud certificates](images/uc_cloud_inventory_flow.svg#only-light)
![Inventory cloud certificates](images/uc_cloud_inventory_flow_dark.svg#only-dark)

CLM signs in to the cloud account with the credentials you give it, lists the certificates, and imports each one. It only sees what those credentials are allowed to read.

## Before you start

Ask the cloud team for read-only credentials:

| Cloud | What you need |
|---|---|
| AWS | An **Access Key ID** and **Secret Access Key** for an IAM principal with `acm:ListCertificates` and `acm:GetCertificate`, and the **Regions** to scan. For another account, add an **Assume Role ARN**. See [AWS ACM Discovery](discovery_aws.md). |
| Azure | The **Tenant ID**, **Client ID** and **Client Secret** of a service principal with `Get` and `List` on Key Vault certificates, and the **Vault URLs**. See [Azure Key Vault Discovery](discovery_azure.md). |
| GCP | A **Service Account JSON** key with `certificatemanager.certificates.list` and `.get`, and the **Projects** (and **Locations**, if not `global`). See [GCP Certificate Manager Discovery](discovery_gcp.md). |

## Steps

1. From the sidebar, select **Discovery Profiles**, click **New discovery profile**, and choose **Cloud → AWS**, **Cloud → Azure** or **Cloud → GCP**.
2. Enter a **Task Name**, the credentials, and the scope: regions, vault URLs, or projects.
3. Turn on **Auto Discovery** to import new cloud certificates on a schedule.
4. Click **Discover**.
5. Repeat for each cloud account or subscription.

## Check the result

- Open [Certificates](certificates.md); the imported certificates are tagged `DISCOVERY IMPORT`.
- [Audit → Discovery Logs](audit.md) shows each run. A run that finds nothing usually means the credentials can't read the certificates; check the permissions.

## Related

- [AWS ACM Discovery](discovery_aws.md)
- [Azure Key Vault Discovery](discovery_azure.md)
- [GCP Certificate Manager Discovery](discovery_gcp.md)
- [Get alerted before certificates expire](uc_expiry_alerts.md)
