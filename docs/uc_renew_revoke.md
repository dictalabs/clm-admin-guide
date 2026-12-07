# Renew, Revoke and Rekey Certificates

**Goal:** certificates replaced before they expire, withdrawn when they must no longer be trusted, and given a new key when needed, with every change recorded.

**Who:** an operator who manages certificates.

## When to use this

- **Renew** — a certificate is close to its expiry date.
- **Revoke** — a private key may be compromised, a server is retired, or a certificate was issued by mistake.
- **Rekey** — you need a new key pair for a GlobalSign Atlas certificate, but want to keep the same fields and expiry date.

## How it works

![Renew, revoke and rekey certificates](images/uc_renew_revoke_flow.svg#only-light)
![Renew, revoke and rekey certificates](images/uc_renew_revoke_flow_dark.svg#only-dark)

All three actions are on the certificate's detail page. CLM sends the action to the CA that issued the certificate and records it in the certificate's history.

## Before you start

- The certificate was issued through, or imported from, a CA that has a [connector](connectors.md) in CLM.
- For certificates imported by [CA inventory discovery](discovery_ca_inventory.md), map the CA or product to a [certificate profile](certificate_profiles.md), so the renewal uses the right rules.

## Steps

### Find the certificate

1. In [Certificates](certificates.md), search by common name or filter the list, for example to find the certificates that expire soon.
2. Open the row's **⋮** menu and choose **View**.

### Renew

1. On the detail page, click **Renew Certificate**.
2. The new certificate appears in [Certificates](certificates.md). Install it on the server before the old one expires.

### Revoke

1. On the detail page, click **Revoke Certificate** and confirm.
2. The certificate's status changes to revoked. Clients that check revocation stop trusting it.

!!! warning
    Revocation can't be undone. Make sure a replacement is installed first if the service must keep running.

### Rekey (GlobalSign Atlas)

1. Create a new key pair and a CSR for it. The current key is refused.
2. On the detail page, click **Rekey (new key, same expiry)** and paste or load the CSR.
3. GlobalSign Atlas issues a new certificate with the same fields and expiry date. The current certificate stays valid, so you can switch over without downtime.

## Check the result

- **Certificate History** on the detail page lists the renewal, revocation or rekey, with the date.
- [Audit](audit.md) records who did it.
- After a renewal, the service presents the new certificate with the new expiry date.

## Related

- [Certificates](certificates.md#viewing-and-managing-a-certificate)
- [Get alerted before certificates expire](uc_expiry_alerts.md)
- [Automate web server certificates with ACME](uc_acme.md) — automatic renewal on the server.
