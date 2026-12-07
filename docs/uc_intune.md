# Deliver Certificates to Intune-Managed Devices

**Goal:** laptops and mobile devices managed by Microsoft Intune get certificates from your CA for Wi-Fi, VPN or device identity, renew them automatically, and lose them when a device is retired.

**Who:** a CLM administrator, with the Microsoft Intune administrator for the Entra app and the Intune SCEP configuration.

## When to use this

- Company devices need certificates for 802.1X Wi-Fi, VPN or access to internal services.
- Devices are already enrolled in Microsoft Intune.
- Certificates should be revoked when a device is retired, deleted or reassigned.

## How it works

![Deliver certificates to Intune-managed devices](images/uc_intune_flow.svg#only-light)
![Deliver certificates to Intune-managed devices](images/uc_intune_flow_dark.svg#only-dark)

Intune tells each device to enroll with the CLM SCEP profile. CLM asks Intune to validate each SCEP challenge, so only devices Intune sent can enroll. The MDM enrollment profile sets auto-renew and what happens to the certificate on Intune events.

## Before you start

- SCEP was enabled when CLM was installed, and the SCEP hostname is reachable from the devices.
- A [Microsoft Intune connector](connectors.md). Its Entra app needs the SCEP challenge validation permission.
- A [certificate profile](certificate_profiles.md) on an EJBCA or Dictalabs CA connector, with **SCEP** under **Available through**.

## Steps

1. **Create the SCEP profile.** In [SCEP Server](scep_server.md#creating-a-new-scep-profile), click **Add SCEP Profile**, choose the certificate profile, and set **Challenge Validation** to **Validated by Microsoft Intune**. Select the Intune connector, or **Automatic**.
2. **Create the MDM enrollment profile.** In [MDM → Enrollment Profiles](mdm.md#creating-a-new-enrollment-profile), click **Add Profile** and set:
    - **Profile Name** — e.g. `Intune Wi-Fi`.
    - **Protocol** **SCEP**, **Certificate Type** (e.g. **Device Identity**) and the **SCEP Profile** from step 1. The **Certificate profile** follows the SCEP profile.
    - **CA Connector** and **Intune Connector**.
    - **Auto-Renew Before Expiry** — on.
    - **Response Policy** — e.g. **Revoke on retire or delete**.

    Click **Save**.
3. **Configure Intune.** In Microsoft Intune, create a SCEP certificate profile that points to the CLM SCEP URL, with the trusted root certificate of your CA, and assign it to the device groups.
4. **Sync devices.** In [MDM → Device Certificates](mdm.md#device-certificates), click **Sync Now** to pull the device list from Intune.

## Check the result

- **Device Certificates** shows the devices, and the **With Certificates** coverage rises as devices enroll.
- Filter **Certificate Coverage** to find devices that are still missing a certificate.
- The device certificates are listed in [Certificates](certificates.md).

## Related

- [MDM](mdm.md)
- [SCEP Server](scep_server.md)
- [Enroll network devices with SCEP](uc_scep.md)
