# Enroll Network Devices with SCEP

**Goal:** routers, switches, firewalls, VPN gateways and wireless controllers get their certificates directly from CLM over SCEP.

**Who:** a CLM administrator sets up the SCEP profile; the network team configures the devices.

## When to use this

- Network devices need certificates for VPN, 802.1X, management interfaces or IPsec.
- The devices support SCEP but not ACME or EST.
- You want each device to use a one-time password instead of a shared secret.

## How it works

![Enroll network devices with SCEP](images/uc_scep_flow.svg#only-light)
![Enroll network devices with SCEP](images/uc_scep_flow_dark.svg#only-dark)

The device downloads the SCEP profile's RA certificate, creates a key, and sends a certificate request with a challenge password. CLM checks the password and the profile's key and validity rules, then issues the certificate through the certificate profile's CA.

## Before you start

- SCEP was enabled when CLM was installed, and the SCEP hostname (e.g. `scep.clm.example.com`) is reachable from the devices. SCEP may use `http://`, because many devices don't support HTTPS. See [Install CLM](install.md).
- A [certificate profile](certificate_profiles.md) on an EJBCA or Dictalabs CA connector, with **SCEP** under **Available through**.

## Steps

1. **Create the SCEP profile.** In [SCEP Server](scep_server.md#creating-a-new-scep-profile), click **Add SCEP Profile** and set:
    - **Profile Name** — e.g. `scep-network`.
    - **Certificate profile** — the profile from *Before you start*.
    - **Challenge Validation** — **Static password** (one secret for all devices) or **One-time passwords** (one per device). Avoid **No challenge**.
    - **Allowed key types**, **Allowed key sizes**, **Default validity (days)** and **Maximum validity (days)**.
    - **Require Manual Approval**, if every enrollment should be approved first.
2. **Get the challenge passwords.** For one-time passwords, open the profile's **⋮** menu, choose **One-time passwords**, set the number and **Valid for (hours)**, and click **Generate**. Copy them now; they are shown only once. See [One-time challenge passwords](scep_server.md#one-time-challenge-passwords).
3. **Check the RA certificate.** Open **RA certificate** from the **⋮** menu and note its SHA-256 fingerprint, so the device configuration can verify it.
4. **Configure the device.** On each device, set the SCEP URL of the profile, the challenge password, the subject name and key size, and enroll. The exact commands depend on the device vendor.

## Check the result

- The device certificate is listed in [Certificates](certificates.md).
- In **One-time passwords**, the password used shows the state **Used**.
- If **Require Manual Approval** is on, the request waits in [Approvals](approvals.md) until it is approved.

## Related

- [SCEP Server](scep_server.md)
- [Deliver certificates to Intune-managed devices](uc_intune.md) — SCEP with Microsoft Intune.
- [Enroll IoT and industrial devices with EST](uc_est.md) — for devices that support EST.
