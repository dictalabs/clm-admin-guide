# Find Every Certificate on Your Network

**Goal:** a complete list of the TLS certificates your servers present, with their expiry dates, kept up to date automatically.

**Who:** a CLM administrator with permission to create discovery profiles.

## When to use this

- You are starting with CLM and don't know how many certificates you have or where they are.
- A certificate expired without warning and you want to stop that happening again.
- Teams buy or create certificates on their own and you need to see them.

## How it works

![Find every certificate on your network](images/uc_discover_network_flow.svg#only-light)
![Find every certificate on your network](images/uc_discover_network_flow_dark.svg#only-dark)

SSL discovery connects to each host and port and reads the certificate the service presents in the TLS handshake. No agent or credentials are needed on the hosts.

## Before you start

- The CLM server can reach the hosts on the ports you want to scan (firewall rules allow it).
- You know which hosts to scan: host names, an IP range, a subnet, or a file with a host list.

## Steps

1. From the sidebar, select **Discovery Profiles**, click **New discovery profile**, and choose **Network → SSL**.
2. Enter a **Task Name** and the **Port(s)** to scan, e.g. `443, 8443`.
3. Under **Discover By**, choose how to list the targets:
    - **Hostname / IP Address** — a few known servers.
    - **IP Address Range** or **Subnet** — a whole network segment.
    - **From File** — a host list exported from another tool.

    See [Discover By options](discovery_ssl.md#discover-by-options) for the format of each.
4. Turn on **Get Full Chain** to also capture the intermediate certificates. Turn on **Include Expired** if you also want certificates that have already expired.
5. Turn on **Auto Discovery** so the scan runs again on a schedule and picks up new certificates.
6. Click **Discover**.

!!! tip
    A single task can scan up to 65,536 host and port targets. Split a large network into several tasks, for example one per subnet.

## Check the result

- Open [Certificates](certificates.md). The certificates found are tagged `DISCOVERY IMPORT`. Sort or filter on expiry to see what expires first.
- Open [Audit → Discovery Logs](audit.md) to see each run, how many certificates it found, and any hosts that could not be reached.
- The [Dashboard](index.md) shows the totals and the certificates that expire soon.

## Related

- [SSL Discovery](discovery_ssl.md) — every field and how the scan works.
- [Get alerted before certificates expire](uc_expiry_alerts.md) — the next step after building the inventory.
- [Find certificates on servers and in Active Directory](uc_servers_ad.md) — certificates that are not served on a port.
