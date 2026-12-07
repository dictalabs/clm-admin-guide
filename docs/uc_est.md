# Enroll IoT and Industrial Devices with EST

**Goal:** only devices you have registered can get a certificate. Each device enrolls once with a one-time bootstrap credential, then renews with its own certificate (mTLS) inside a renewal window you set.

**Who:** a CLM administrator sets up the EST profile and registers the devices; the device or manufacturing team loads the bootstrap credential.

## When to use this

- IoT devices, sensors, PLCs, meters or other industrial equipment need device identity certificates.
- You must control exactly which devices may enroll, and block or retire a device if it is lost or compromised.
- Devices should renew on their own, without anyone handling a password again.

## How it works

![Enroll IoT and industrial devices with EST](images/uc_est_flow.svg#only-light)
![Enroll IoT and industrial devices with EST](images/uc_est_flow_dark.svg#only-dark)

Each device is registered on the EST profile with an identifier that must match the common name in its CSR. The first enrollment uses a one-time bootstrap credential. After that, the device signs in with its current certificate to renew. Each renewal uses a new key, and the old certificate is revoked as superseded.

## Before you start

- EST was enabled when CLM was installed. For certificate-based authentication (mTLS), the CA bundle that issues the devices' client certificates is set with `CLM_EST_CLIENT_CA`. See [EST client certificates (mTLS)](install.md#est-client-certificates-mtls).
- A [certificate profile](certificate_profiles.md) on an EJBCA or Dictalabs CA connector, with **EST** under **Available through**.

## Steps

1. **Create the EST profile.** In [EST Server](est_server.md#creating-a-new-est-profile), click **Add EST Profile** and set:
    - **Certificate profile** — the profile from *Before you start*.
    - **Client authentication** — **Either** (bootstrap credential for the first enrollment, certificate for renewals) or **Both**.
    - **Client certificate trust anchor** — **Trust anchor from CA connector**, or paste the PEM.
2. **Set the enrolment policy.**
    - **Allowed key types** and sizes or curves, e.g. **EC** with **P-256**.
    - **Required organizational unit (OU)**, if every device CSR must carry one OU.
    - **Require registered devices** — turn it on.
    - **Renewal window** — e.g. **After % of the certificate lifetime** `70`, or **Days before expiry** `30`.

    Click **Create EST Profile**.
3. **Register the devices.** Open the profile's **⋮** menu, choose **Devices**, and click **Register device** for each one. Enter the **Device identifier** (the common name the device will use) and a **Label**. Copy the bootstrap credential; it's shown once.
4. **Load the credential on the device.** Configure the device's EST client with the EST URL and the bootstrap credential, and let it enroll.
5. **Let it renew.** When the renewal window opens, the device renews with its current certificate and a new key.

## Check the result

- In **Devices**, the device changes from **Pending** to **Active**, with **Certificate expires** and **Last enrolled** filled in.
- Filter on **Needs attention** to find devices with *Renewal overdue*, *Certificate expired* or *Old certificate not revoked*.
- A device that is not registered is refused.

## Handling a lost or replaced device

- **Block** — the device can't enroll or renew, and its active certificates are revoked with the reason you choose. **Unblock** returns it to **Pending** with a new bootstrap credential.
- **Retire** — the device can never enroll again, and its active certificates are revoked. This can't be undone.
- **Reset bootstrap credential** — if the first credential was lost before the device enrolled.

## Related

- [EST Server](est_server.md)
- [Enroll network devices with SCEP](uc_scep.md)
- [Enroll devices with CMP](uc_cmp.md)
