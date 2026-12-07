# Enroll Devices with CMP

**Goal:** devices and systems that speak CMP (Certificate Management Protocol) get their certificates from CLM through a CMP endpoint.

**Who:** a CLM administrator sets up the CMP profile; the device or system owner configures the CMP client.

## When to use this

- Telecom equipment, industrial systems or software that supports CMP, for example OpenSSL's `openssl cmp` client.
- A vendor or standard requires CMP for certificate enrollment.

## How it works

![Enroll devices with CMP](images/uc_cmp_flow.svg#only-light)
![Enroll devices with CMP](images/uc_cmp_flow_dark.svg#only-dark)

The CMP profile sets the certificate profile and the endpoint path. CLM pushes the profile's configuration to the CMP endpoint. Clients authenticate with the profile's shared secret, and CLM issues the certificate through the certificate profile's CA, or holds it for approval.

## Before you start

- CMP was enabled when CLM was installed. See [Install CLM](install.md).
- A [certificate profile](certificate_profiles.md) on an EJBCA or Dictalabs CA connector, with **CMP** under **Available through**.

## Steps

1. **Create the CMP profile.** In [CMP Server](cmp_server.md#creating-a-new-cmp-profile), click **Add CMP Profile** and set:
    - **Name** and **Endpoint Path**.
    - **Certificate profile** — the profile from *Before you start*.
    - **Auto Push Config** — on, so changes reach the CMP endpoint without a manual sync.
    - **Require Manual Approval**, if every enrollment should be approved first.
2. **Generate the shared secret.** Open the profile's **⋮** menu and choose **Generate secret**. Give it to the client owner over a secure channel.
3. **Sync the configuration.** If the profile shows **Not synced**, choose **Sync config** from the **⋮** menu.
4. **Configure the client.** Set the **CMP URL** from the profile list (use the copy button) and the shared secret on the CMP client, and send the enrollment request.

## Check the result

- The profile shows **Active** and **Synced**.
- The certificate is listed in [Certificates](certificates.md), and the CMP Server summary cards count the order.
- If **Require Manual Approval** is on, the request waits in [Approvals](approvals.md).

## Related

- [CMP Server](cmp_server.md)
- [Enroll IoT and industrial devices with EST](uc_est.md)
- [Enroll network devices with SCEP](uc_scep.md)
