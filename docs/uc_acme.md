# Automate Web Server Certificates with ACME

**Goal:** web servers get and renew their own TLS certificates from your CA with certbot or another ACME client, with no manual requests.

**Who:** a CLM administrator sets up the ACME profile; the server owner runs the ACME client.

## When to use this

- Many web servers, reverse proxies or Kubernetes ingresses need TLS certificates.
- Certificate validity is getting shorter and manual renewal can't keep up.
- Teams already use certbot, acme.sh or cert-manager and want the same flow with your CA.

## How it works

![Automate web server certificates with ACME](images/uc_acme_flow.svg#only-light)
![Automate web server certificates with ACME](images/uc_acme_flow_dark.svg#only-dark)

The ACME profile gives a directory URL that clients talk to. An External Account Binding (EAB) key ties the client's ACME account to your organization. The client proves it controls the domain with an **http-01** or **dns-01** challenge, then CLM issues the certificate through the profile's CA. The client renews it on its own before it expires.

## Before you start

- ACME was enabled when CLM was installed, and the ACME hostname (e.g. `acme.clm.example.com`) resolves and is reachable from the web servers. See [Install CLM](install.md).
- A [certificate profile](certificate_profiles.md) on an EJBCA or Dictalabs CA connector, with **ACME** under **Available through** and your domains under **Allowed domains**.
- On each web server: an ACME client such as certbot, and either port 80 open for **http-01** or access to the DNS zone for **dns-01**.

## Steps

1. **Create the ACME profile.** In [ACME Server](acme_server.md#creating-a-new-acme-profile), click **Add ACME Profile** and set:
    - **Endpoint Name** (e.g. `acme-web`) and **Directory Path** (e.g. `/acme/directory`).
    - **Certificate profile** — the profile from *Before you start*. Only profiles that allow ACME are listed.
    - **Rate Limits**, if you want to limit certificates per domain or orders per account.
2. **Create an EAB key.** On the **External Account Keys** tab, click **New key** and choose the ACME profile. Copy the **Key ID** and **HMAC key**.
3. **Run the ACME client.** On the web server, register and request a certificate. With certbot:

    ```bash
    sudo certbot certonly --standalone \
      --server https://acme.clm.example.com/acme/directory \
      --eab-kid <Key ID> --eab-hmac-key <HMAC key> \
      -d www.example.com
    ```

    Use the directory URL shown in the **Directory** column of the profile. `--standalone` answers the **http-01** challenge on port 80; use a DNS plugin for **dns-01**.
4. **Install and renew.** Point the web server at the certificate certbot saved. certbot's renewal timer renews it before it expires.

## Check the result

- The **Orders** tab shows the order with status **Valid** and the challenges as passed.
- The **Accounts** tab shows the new ACME account, in the organization of the EAB key.
- The certificate is listed in [Certificates](certificates.md).
- `sudo certbot renew --dry-run` shows that renewal works.

## Related

- [ACME Server](acme_server.md)
- [Certificate Profiles](certificate_profiles.md)
- [Issue a TLS certificate from your private CA](uc_private_tls.md) — the manual way.
