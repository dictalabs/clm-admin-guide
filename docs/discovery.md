# Discovery

**Discovery** finds certificates that already exist in your environment — on network hosts, filesystems, SSH servers, Active Directory, proxies, cloud key stores, and certificate authorities — so they can be inventoried, tracked for expiry, and brought under CLM's management.

## Discovery Profiles

Every discovery source is listed in one place. From the sidebar, select **Discovery Profiles**.

![Discovery Profiles overview](images/discovery_profiles_overview.png)

### Discovery Profiles overview

Summary cards show **Total Profiles** (all sources), **Running** (scanning now), **Completed** (last run succeeded), and **Failed** (last run failed).

### Search and filter

- **Search discovery profiles** — by name.
- **Source**, **Status** — narrow the list.
- **Clear All** — resets all filters.

### Discovery profiles list

| Column | Description |
|---|---|
| Name | The discovery task's name. |
| Source | The discovery type, e.g. `SSL`, `EJBCA`, `GlobalSign`. |
| Target / Connector | What the task scans, e.g. `google.com:443`, or the CA connector and CA it reads. |
| Schedule | `Manual`, or the Auto Discovery schedule. |
| Last Run | When the task last ran. |
| Status | Result of the last run, e.g. Completed or Failed. |
| Actions | **View results**, **Run now**, or **Delete** from the row's **⋮** menu. |

### Creating a discovery profile

Click **New discovery profile** (top right) and choose a source:

![New discovery profile — choose a source](images/discovery_new_profile_picker.png)

| Group | Source | Page |
|---|---|---|
| **Network** | SSL | [SSL Discovery](discovery_ssl.md) — certificates presented on a host's listening ports. |
| | File Scan | [File Scan (File-based Discovery)](discovery_filescan.md) — certificate files on the CLM server's local filesystem. |
| | SSH | [SSH-based Discovery](discovery_ssh.md) — certificates on Unix/Linux hosts, read over an SSH session. |
| | AD CS | [Active Directory / AD CS Discovery](discovery_adcs.md) — user, computer, service, and CA-issued certificates from AD over LDAP. |
| | Proxy | [Proxy Server Discovery](discovery_proxy.md) — certificates seen via a corporate proxy. |
| **Cloud** | AWS | [AWS ACM Discovery](discovery_aws.md) — certificates in AWS Certificate Manager. |
| | Azure | [Azure Key Vault Discovery](discovery_azure.md) — certificates in one or more Azure Key Vaults. |
| | GCP | [GCP Certificate Manager Discovery](discovery_gcp.md) — certificates in Google Cloud Certificate Manager. |
| **Certificate authority** | DigiCert, GlobalSign, EJBCA, DictaLabs CA | [CA Inventory Discovery](discovery_ca_inventory.md) — certificates already issued by a CA, read through its CA connector. |

Every source opens a task form with an on-screen **Help** panel, a **Discover** button to run the scan immediately, and an **Auto Discovery** toggle to run it on a recurring schedule instead (scheduled discovery tasks then appear under [Settings → Scheduler](settings.md)). Certificates found by any discovery type appear in [Certificates](certificates.md) tagged with protocol `DISCOVERY IMPORT`, and every run is recorded in [Audit → Discovery Logs](audit.md#discovery-logs).

!!! note
    All credential fields across every discovery type are encrypted at rest and are never returned in API responses once saved.
