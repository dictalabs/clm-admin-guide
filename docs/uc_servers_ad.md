# Find Certificates on Servers and in Active Directory

**Goal:** certificates stored as files on servers, held in Active Directory, or seen through a corporate proxy, added to the CLM inventory.

**Who:** a CLM administrator, with a service account from the server or Active Directory team.

## When to use this

- Certificates sit in files on Linux servers and are not served on a port a network scan can reach.
- Active Directory holds user, computer, service and CA certificates you want in CLM.
- Traffic goes through a corporate proxy (Zscaler, Blue Coat or Palo Alto) and you want the certificates seen there.

## How it works

![Find certificates on servers and in Active Directory](images/uc_servers_ad_flow.svg#only-light)
![Find certificates on servers and in Active Directory](images/uc_servers_ad_flow_dark.svg#only-dark)

Each source uses its own way to read certificates:

| Source | How CLM finds certificates |
|---|---|
| [SSH](discovery_ssh.md) | Signs in to a Unix or Linux host over SSH and searches the **Search Path** for certificate files. |
| [File Scan](discovery_filescan.md) | Reads certificate files and keystores (`.pfx`, `.p12`, `.jks`) from one path on the CLM server itself. |
| [AD CS](discovery_adcs.md) | Binds to a domain controller over LDAP and reads the certificates of user, computer, service and CA objects. |
| [Proxy](discovery_proxy.md) | Either tunnels a TLS handshake to each target through the proxy (**Active TLS**), or asks the proxy vendor's API for its certificate list (**Vendor API**). |

## Before you start

- **SSH:** the host, an account with read access to the certificate paths, and its password or private key.
- **File Scan:** a path on the CLM server, and the passwords of any keystores in it.
- **AD CS:** the **Domain Controller** URL (`ldaps://` recommended), the **Base DN**, and a bind user and password.
- **Proxy:** the proxy URL and targets, or the vendor's API URL and an API token or account.

See the **Permissions required** section on each source's page.

## Steps

1. From the sidebar, select **Discovery Profiles**, click **New discovery profile**, and choose the source.
2. Enter a **Task Name**, the connection details, and the account.
3. Say what to read:
    - **SSH** — the **Search Path** (e.g. `/etc/ssl`) and **File Formats**.
    - **File Scan** — the **Path to Scan**, **Recursive**, **File Formats** and **Keystore passwords**.
    - **AD CS** — the **Scopes**: **User**, **Computer**, **Service**, **CA-issued**.
    - **Proxy** — the **Mode**: **Active TLS** or **Vendor API**.
4. Turn on **Auto Discovery** if the source should be scanned on a schedule.
5. Click **Discover**.
6. Repeat for each server or source.

## Check the result

- Open [Certificates](certificates.md); the certificates found are tagged `DISCOVERY IMPORT`.
- [Audit → Discovery Logs](audit.md) shows each run, with the details of any sign-in or path errors.

## Related

- [SSH-based Discovery](discovery_ssh.md), [File Scan](discovery_filescan.md), [AD CS Discovery](discovery_adcs.md), [Proxy Server Discovery](discovery_proxy.md)
- [Active Directory](active_directory.md)
- [Find every certificate on your network](uc_discover_network.md)
