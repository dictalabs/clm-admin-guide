# Get Alerted Before Certificates Expire

**Goal:** the right people get an email well before a certificate or CRL expires, so it can be renewed in time.

**Who:** a CLM administrator.

## When to use this

- An expired certificate has caused an outage before.
- Certificates are found by discovery or issued outside CLM, and nobody renews them automatically.
- A CRL must be published again before it expires, or clients will reject certificates.

## How it works

![Get alerted before certificates expire](images/uc_expiry_alerts_flow.svg#only-light)
![Get alerted before certificates expire](images/uc_expiry_alerts_flow_dark.svg#only-dark)

An alert checks for certificates or CRLs that expire within the number of days you set, and sends an email through an SMTP connector at the daily send time.

## Before you start

- An [SMTP Server connector](connectors.md#example-smtp-server-connector) that can send email from CLM.
- The certificates are in CLM: issued through CLM, imported, or found by [discovery](uc_discover_network.md).

## Steps

1. From the sidebar, select **Alerts** and click **Add Alert**.
2. Fill in the form (see [Creating a new alert](alerts.md#creating-a-new-alert)):
    - **Name** — e.g. `Certificates expiring in 30 days`.
    - **Provider** — the SMTP connector.
    - **Alert Type** — **Certificate Expiry Alert**.
    - **Days** — `30`.
    - **Daily Send Time** — e.g. `08:00`.
    - **Notification Emails** — up to 5 addresses, e.g. the PKI team's mailbox. Click **Add** after each one.
    - **Status** — **Active**.
3. Click **Create**.
4. Add more alerts for other warning times, e.g. 14 and 7 days, or another team's mailbox.
5. For CRLs, add an alert with **Alert Type** **CRL Expiry Alert**.

!!! tip
    Use several alerts with different **Days** values: an early one to plan the renewal, and a late one as a final warning.

## Check the result

- The alert is listed on the [Alerts](alerts.md) page as **Active**, and the **Active Alerts** count goes up.
- The recipients get the email at the daily send time when certificates are within the warning period.
- If no email arrives, check the SMTP connector with **Test Connection**.

## Related

- [Alerts](alerts.md)
- [Renew, revoke and rekey certificates](uc_renew_revoke.md)
- [Automate web server certificates with ACME](uc_acme.md) — renewal without manual steps.
