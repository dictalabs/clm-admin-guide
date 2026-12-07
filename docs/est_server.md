# EST Server

**EST** (Enrollment over Secure Transport) profiles let clients enroll for certificates over HTTPS, optionally using mutual TLS for client authentication.

## Accessing EST Server

From the sidebar, select **Protocols → EST Server**.

![EST Server page overview](images/est_server_page_overview.png)

### EST Server overview

Summary cards show **Total Orders**, **Success Rate**, **Active Orders**, **Failed Orders**, **Avg Processing** time, and **Active Accounts**.

### Search and filter

- **Search** — by name or keyword.
- **Connectors**, **Status** — narrow the list.
- **Clear All** — resets all filters.

### EST profiles list

| Column | Description |
|---|---|
| Name | Profile name. |
| Enrolment URL | The EST enrollment endpoint clients connect to. |
| Connector | The [connector](connectors.md)/CA backing this profile. |
| Status | Active or Inactive. |
| Actions | View, edit, delete, or **Devices** (see [Devices](#devices)). |

## Creating a new EST profile

1. Click **Add EST Profile** (top right).
2. Fill in the form:

    ![Create EST Profile form](images/create_est_profile_form.png)

    - **Name*** — the EST profile name.
    - **Certificate profile*** — the [certificate profile](certificate_profiles.md) used for enrollments. The profile decides the CA connector and what is issued. The stricter of the profile's rules and this protocol profile's rules applies. Only profiles that allow the **EST** channel are listed.
    - **Connector***
    - **Publish to AD** — optionally publish issued certificates to Active Directory (see [Active Directory](active_directory.md)).
    - **Description**
    - **Status** — Active or Inactive.
    - **Require Manual Approval** — route enrollments through [Approvals](approvals.md).
    - **Client authentication** — how EST authenticates enrolling clients:
        - **HTTP Basic credentials**
        - **TLS client certificate**
        - **Either — accept whichever the client presents**
        - **Both — require credentials and a certificate**
        - **None** — only offered when editing an existing profile that is already set to None; it cannot be selected on a new profile or re-selected once a profile has been switched away from it. A profile left on None shows a warning that EST refuses every enrollment on it (403) until an authentication mode is chosen and saved.
    - **Client certificate trust anchor (PEM)** — shown when a certificate-based authentication mode is used. Either select **Trust anchor from CA connector** (the connector's CA chain is fetched and stored as the trust anchor on save) or paste PEM certificate(s) directly — a pasted PEM takes precedence over the connector's chain.

    - **Enrolment policy** — which keys and devices this profile accepts, and when certificates may be renewed:
        - **Allowed key types** — **RSA**, **EC**, **Ed25519**, **Ed448**, **ML-DSA**. Leave everything unticked to accept any key that meets the minimum strength (RSA 2048, EC P-256).
        - **Allowed RSA key sizes** — 2048, 3072, 4096 bits.
        - **Allowed EC curves** — P-256, P-384, P-521.
        - **Required organizational unit (OU)** — when set, every CSR must carry exactly this one OU in its subject.
        - **Require registered devices** — only devices registered on this profile may enroll (see [Devices](#devices)). This needs client authentication mode **Either** or **Both**, and a trust anchor.
        - **Renewal window** — renewal opens at whichever comes first: **After % of the certificate lifetime** or **Days before expiry**. Leave both empty to allow renewal at any time. A renewal must always use a new key pair, and the certificate it replaces is revoked as superseded.
        - **Require hardware key attestation** — not available yet (the key attestation standard is still a draft), so it can't be switched on.

    When **Client authentication** uses HTTP Basic credentials, the username and password are generated when you save the profile and shown once.

3. Click **Create EST Profile** to save.

## Devices

Open an EST profile's **⋮** menu and choose **Devices** to manage the devices registered to enroll on it.

- **Register device** — enter the **Device identifier** (must equal the common name in the device's CSR; letters, digits and `. _ : @ -`, up to 128 characters) and an optional **Label**. The device gets a one-time bootstrap credential for its first enrollment. It's shown once. After that, the device renews with its certificate.
- The list shows each device's **Status** (**Pending**, **Active**, **Blocked**, **Retired**), **Certificate expires**, **Last enrolled**, and an **Attention** flag (e.g. *Renewal overdue*, *Certificate expired*, *Old certificate not revoked*). Filter by **All devices** or **Needs attention**.
- Row actions:
    - **Reset bootstrap credential** — generates a new one-time credential. The previous one stops working immediately.
    - **Block** — the device can no longer enroll or renew, and every active certificate it holds is revoked with the reason you choose (e.g. *Key compromise*). Revoked certificates can't be restored.
    - **Unblock** — the device returns to **Pending** and may enroll again with a new bootstrap credential.
    - **Retire** — decommissions the device for good. It can never enroll again and every active certificate it holds is revoked. This can't be undone.

!!! note
    Until **Require registered devices** is turned on in the profile, registered devices don't restrict enrollment.

!!! note
    HTTPS enforcement, refusal of unverifiable client identity, and the authentication failure lockout are fixed security behavior and are no longer configurable — there is no environment or settings toggle for them.
