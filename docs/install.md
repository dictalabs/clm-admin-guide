# **CLM Deployment Guide**

This guide explains how to install **CLM** on a Linux server using the **Certinium Package**. The package includes the `clm.sh` wizard, which installs the prerequisites, asks for your URLs, database and admin account, writes all configuration files, and starts the services. You only need to answer the wizard's questions.

---

## **1. Minimum Requirements**

| Resource | Specification |
| --- | --- |
| **Operating System** | Ubuntu or Debian (apt) · RHEL, Rocky Linux, AlmaLinux, CentOS Stream, Oracle Linux or Fedora (dnf/yum) |
| **CPU** | 8 cores |
| **Memory (RAM)** | 16 GB |
| **Disk Space** | 200 GB |
| **Access** | A user with `sudo` rights |

Docker, Docker Compose, Nginx, Certbot, curl and openssl don't need to be installed in advance. The wizard installs them.

---

## **2. Package Contents**

Unzip the package on the server and open the folder:

```bash
sudo apt update && sudo apt install unzip -y     # or: sudo dnf install unzip -y
unzip Certinium-package.zip
cd CLM-package
chmod +x clm.sh get-machine-id.sh
```

| File / folder | Purpose |
| --- | --- |
| `clm.sh` | The install and management wizard |
| `get-machine-id.sh` | Reads the machine ID needed for the licence |
| `docker-compose.registry.yml` | Backend services (protocol servers and the local database are optional profiles) |
| `docker-compose.web.yml` | Frontend (web app) |
| `templates/` | Templates for `.env`, `config.json` and the Nginx sites |
| `images/` | Image archives for the backend and frontend, and `SHA256SUMS` |
| `docs/` | Release notes |

The wizard also creates these files and folders:

| Generated | Purpose |
| --- | --- |
| `.env` | Backend settings and secrets (`chmod 600`). **Do not share this file.** |
| `config/config.json` | Frontend configuration |
| `nginx/` | Nginx site files, installed in `/etc/nginx` as `clm-<host>` |
| `backups/` | Database backups taken before each update |

---

## **3. DNS Entries**

Each CLM service needs its own hostname. Create DNS records that point to this server for:

| Service | Example hostname | Required |
| --- | --- | --- |
| API | `api.clm.example.com` | Yes |
| Web app | `clm.example.com` or `app.clm.example.com` | Yes |
| ACME | `acme.clm.example.com` | Only if you enable ACME |
| SCEP | `scep.clm.example.com` | Only if you enable SCEP |
| EST | `est.clm.example.com` | Only if you enable EST |
| CMP | `cmp.clm.example.com` | Only if you enable CMP |

!!! warning "API and web app hostnames must match"
    The API and web app hostnames must be the same apart from an `api` (or `app`) label. For example, API `api.clm.example.com` works with app `clm.example.com` or `app.clm.example.com`.

    If they don't match (for example API `api.clm.example.com` with app `portal.example.com`), you can log in, but every save, create or delete in the web app fails with `403 CSRF_FAILED`. The wizard checks this and suggests matching pairs.

If you'll use **Let's Encrypt** certificates, the DNS records must already point to the server's public IP before you run the install.

---

## **4. Get the Licence**

The licence is bound to the server's machine ID. Get it first:

```bash
sudo ./get-machine-id.sh
```

The script prints the machine ID and saves it in `machine-id.txt`. Send this file to Dictalabs Support (support@dictalabs.com) to get your licence file.

When you receive the licence, put it in the package folder (next to `clm.sh`) and name it exactly `license.lic.xml`:

```bash
cp /path/to/received-licence.xml ./license.lic.xml
```

!!! tip
    You can also add the licence later. Copy it into the package folder as `license.lic.xml`, then run `sudo ./clm.sh restart`. All CLM containers read the licence from this file.

---

## **5. Run the Install Wizard**

Start the wizard:

```bash
sudo ./clm.sh install
```

You can also run `sudo ./clm.sh` with no argument to open an interactive menu (see [Managing CLM](#7-managing-clm)).

The wizard goes through these steps:

### **Step 1: Prerequisites**

The wizard detects the operating system and installs anything that's missing: Docker and Compose, Nginx, Certbot, curl and openssl. It also opens ports **80**, **443** and **8444** in the firewall (firewalld or ufw) and configures SELinux where it's enabled. Port 8444 is used only for certificate-based login to the API.

### **Step 2: Licence**

If `license.lic.xml` is already in the package folder, the wizard uses it. Otherwise it asks for the path of the licence file and copies it into the folder as `license.lic.xml`.

### **Step 3: Protocol servers**

Choose the enrollment protocol servers to run by number: `1` ACME, `2` SCEP, `3` EST, `4` CMP. For example, enter `1,3` for ACME and EST, `a` for all, or `0` for none (only the CLM API and web app run).

The wizard only runs the servers you select, and only asks for their URLs and creates their Nginx files.

### **Step 4: URLs**

Enter the **API URL**, the **App URL**, and the URL of each protocol server you selected.

- Use the format `https://hostname`, for example `https://api.clm.example.com`, with no port and no path. Nginx serves every host on port 443.
- If you leave out `https://`, the wizard adds it. It also removes a trailing `/` or `/api/v1`.
- Each service needs its own hostname.
- Only SCEP may use `http://`, because many SCEP devices don't support HTTPS.

The wizard uses these URLs to fill in the related settings in `.env` (allowed origins, allowed hosts and the cookie domain).

### **Step 5: Database**

Choose where the CLM database runs:

- **On this machine:** enter a database name, username and password. A PostgreSQL container creates the database and user. Press **Enter** at the password prompt to generate a strong password. A generated password is shown on screen right away and again in the final summary. A password you type yourself is never printed.
- **External server:** enter the IP address or hostname, port, database name, username and password. The wizard tests the connection. The database and user must already exist.

### **Step 6: Protocol certificates**

- **CMP** (if selected): the wizard doesn't ask anything here. It creates the CMP server's internal TLS keystore and certificate automatically. On a re-run, it keeps the existing keystore.
- **EST** (if selected): the wizard doesn't ask anything here either. By default, EST devices enroll with HTTP Basic (username and password), and certificate-based EST authentication (mTLS) is off. To turn mTLS on later, see [EST client certificates](#est-client-certificates-mtls).

### **Step 7: Admin account**

Enter the username, email and password for the first CLM administrator.

### **Step 8: Images**

The wizard checks the SHA256 checksums of the archives in `images/` and loads them into Docker. Images that are already loaded are skipped. If the package has no image archives, the wizard asks for the image tags and downloads them from the registry.

### **Step 9: SSL certificates and Nginx**

SSL is required. Choose one option:

- **Your own certificate files:** enter the paths to the certificate and private key. You can use one wildcard or SAN certificate for all hosts, or one certificate per host. The wizard checks that the files exist, are in PEM format, and that the key matches the certificate. If any check fails, it asks again. It warns you if a certificate has expired or doesn't cover the hostname.
- **Let's Encrypt:** the wizard requests a certificate for each host with Certbot. If a host doesn't get a certificate, the wizard asks for certificate files for that host.

Finally, the wizard tests the Nginx configuration (`nginx -t`). If the test fails, it removes the CLM Nginx files again and stops the install.

!!! note "Secrets"
    The wizard generates all secret keys automatically (application, JWT, encryption, Redis and internal tokens). A re-run never replaces existing secrets. When you re-run `install`, your current values are offered as defaults.

---

## **6. Verify the Installation**

Check that all services are running and healthy:

```bash
sudo ./clm.sh status
```

The status command shows each container's health, checks the API and the web app, and lists the URLs. Then open the **App URL** in a browser and log in with the admin account from Step 7. See [Home → Login](index.md#login).

---

## **7. Managing CLM**

Run `sudo ./clm.sh` with no argument to open the menu, or pass a command directly:

| Menu | Command | What it does |
| --- | --- | --- |
| 1 | `machine-id` | Reads the machine ID for the licence and saves it in `machine-id.txt` |
| 2 | `prereqs` | Checks and installs the prerequisites, opens the firewall, configures SELinux |
| 3 | `install` | Runs the install wizard. On a re-run, current values are the defaults and existing secrets are kept |
| 4 / 5 | `start` / `stop` | Starts or stops all services. `stop` never deletes data |
| 6 | `restart [all \| service...]` | With no argument, lists the services (clm-api, celery_worker, celery_beat, redis, postgres, the enabled protocol servers, clm-web-app) to choose by number, e.g. `1,6`, or `a` for all. The chosen containers are recreated, so changes to `.env` and `config.json` take effect |
| 7 | `update` | Updates the services, SSL certificates or URLs (see below) |
| 8 | `status` | Shows container health, checks the API and the web app, and lists the URLs |
| 9 | `logs [service]` | Follows the logs of a service |
| 10 | `uninstall` | Removes the containers. Local data is deleted only if you type `DELETE` |

### **Updating CLM**

Run `sudo ./clm.sh update` and choose what to update:

1. **Services (new CLM version):** put the new image archives in `images/` and select this option. The wizard loads the new images, **backs up the database** to `backups/`, starts the new version and runs a health check. Press **Enter** to deploy the newest version in `images/`, or type another version.

    !!! warning
        There is no automatic rollback. If the health check fails, the new version stays deployed. Check the logs and run `update` again with another version.

2. **SSL certificates:** shows each host's current certificate and expiry date, then runs the SSL step again. Press **Enter** at a path prompt to keep the current file. With Let's Encrypt, `certbot renew` runs for each host and only renews certificates that expire within 30 days. Nginx is reloaded and the CLM services keep running.

3. **URLs:** lists the current URLs with numbers. Enter one number (e.g. `1`), several (`1,3`), or `a` to go through all of them. Press **Enter** to keep a URL. The same rules as in the install wizard apply, including the API/App hostname check.
    - The wizard updates `.env`, `config/config.json` and the Nginx files. It saves the previous `.env` as `.env.bak.<date>`.
    - The SSL step runs next, because a new hostname needs a certificate that covers it. Its DNS record must point to this server.
    - Nginx sites for hostnames that are no longer used are disabled and kept as `.bak`.
    - Finally, all services except PostgreSQL and Redis restart so they use the new URLs.

### **EST client certificates (mTLS)**

To let EST devices authenticate with client certificates:

1. Copy the CA bundle (`.pem`) of the CAs that issue the devices' client certificates to the server.
2. Add `CLM_EST_CLIENT_CA=/path/to/est-client-ca.pem` to `.env`.
3. Run `sudo ./clm.sh install` again.

Without this bundle, Nginx doesn't request client certificates on the EST host, and EST devices enroll with HTTP Basic credentials only. To set the authentication mode per EST profile, see [EST Server](est_server.md).

---

## **8. Ports**

Nginx serves all CLM hostnames on port **443** (HTTPS). The services listen on these host ports behind Nginx:

| Service | Host port | Note |
| --- | --- | --- |
| API | 8000 | Served through the API hostname |
| ACME | 8001 | Only if ACME is enabled |
| SCEP | 8002 | Only if SCEP is enabled |
| EST | `127.0.0.1:8013` | Only if EST is enabled. The container still listens on 8003 |
| Web app | 8090 | Default. Change it with `CLM_WEB_PORT` in `.env` |
| Certificate login | 8444 | Opened in the firewall. Used only for certificate-based login to the API |

PostgreSQL (5432) and Redis (6379) listen on `127.0.0.1` only.
