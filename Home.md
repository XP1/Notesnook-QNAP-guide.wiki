# Notesnook QNAP guide

Guide for self-hosting Notesnook on QNAP Container Station.

## Getting started

QNAP Container Station does not support ENV files directly, so we must make the necessary changes.

First, start with a clean working directory, where you will download the latest Docker files and also the [src/Docker](https://github.com/XP1/Notesnook-QNAP-guide) files.

```shell
# Download the latest Docker files.
wget https://raw.githubusercontent.com/streetwriters/notesnook-sync-server/master/docker-compose.yml
wget https://raw.githubusercontent.com/streetwriters/notesnook-sync-server/master/.env
```

There should be a "Container" shared folder on the NAS. If not, create it. After making the config file changes locally, copy and paste the "Docker" folder into the "Container" shared folder.

## Configuration

### Notesnook config

#### [`.env`](https://github.com/XP1/Notesnook-QNAP-guide/blob/main/src/Docker/Notesnook/.env)

Configure the Notesnook `.env` file.

`NOTESNOOK_API_SECRET` string must be fewer than 128 characters. A long string causes login failure.

##### Example

```ini
INSTANCE_NAME=notesnook.local.network
NOTESNOOK_API_SECRET=
DISABLE_SIGNUPS=false
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_HOST=
SMTP_PORT=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_SERVICE_SID=
NOTESNOOK_CORS_ORIGINS=
NOTESNOOK_APP_PUBLIC_URL=https://app.notesnook.com
MONOGRAPH_PUBLIC_URL=https://monograph.notesnook.local.network:5265
AUTH_SERVER_PUBLIC_URL=https://auth.notesnook.local.network:5265
ATTACHMENTS_SERVER_PUBLIC_URL=https://s3.notesnook.local.network:5265
MINIO_ROOT_USER=
MINIO_ROOT_PASSWORD=
```

#### [`docker-compose.yml`](https://github.com/XP1/Notesnook-QNAP-guide/blob/main/src/Docker/Notesnook/docker-compose.yml)

Configure the Notesnook `docker-compose.yml` file. Because QNAP Container Station does not support ENV files directly, the environment variables must be replaced with the values manually.

##### Replacements

Set the full path for the Notesnook `.env` file on the NAS:

```yaml
x-env-files: &env-files
  - /share/CACHEDEV1_DATA/Container/Docker/Notesnook/.env
```

Find each environment variable starting with "`${`". Set environment variables:

```yaml
# IDENTITY_SERVER_URL: ${AUTH_SERVER_PUBLIC_URL}
IDENTITY_SERVER_URL: http://identity-server:8264

# NOTESNOOK_APP_HOST: ${NOTESNOOK_APP_PUBLIC_URL}
NOTESNOOK_APP_HOST: https://app.notesnook.com

# S3_SERVICE_URL: "${ATTACHMENTS_SERVER_PUBLIC_URL}"
# S3_SERVICE_URL: "http://notesnook-s3:9000"
S3_SERVICE_URL: "https://s3.notesnook.local.network:5265"

# PUBLIC_URL: ${MONOGRAPH_PUBLIC_URL}
PUBLIC_URL: https://monograph.notesnook.local.network:5265
```

If you set a custom `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD`, then replace `${MINIO_ROOT_USER:-minioadmin}` and `${MINIO_ROOT_PASSWORD:-minioadmin}` as well.

### Nginx config

An HTTPS server is required. Nginx will serve HTTPS and act as a reverse proxy for the Notesnook HTTP servers on the host.

#### [`SSL.sh`](https://github.com/XP1/Notesnook-QNAP-guide/blob/main/src/Docker/Nginx/SSL.sh)

This script will create a self-signed certificate for the server. If you are using an SSL service, you can skip this step.

Run in the "`/Docker/Nginx/`" directory and copy the "`ssl`" folder to the NAS directory "`/Container/Docker/Nginx/`". Script works on Fedora Linux.

Replace the variables with your domain info:

```shell
ORG="Administrator"
DOMAIN="local.network"
DAYS_VALID=30000
```

#### `hosts`

After trusting the self-signed certificates, add the domains to the "hosts" file, which may be located at "`/etc/hosts`".

Add the following with your private NAS IP and domain info to the bottom:

```
# Notesnook.
10.0.1.1 notesnook.local.network sync.notesnook.local.network auth.notesnook.local.network events.notesnook.local.network monograph.notesnook.local.network s3.notesnook.local.network
```

#### [`nginx.conf`](https://github.com/XP1/Notesnook-QNAP-guide/blob/main/src/Docker/Nginx/nginx.conf)

Replace the `ssl_certificate` and `server_name` entries with your domain info.

```
ssl_certificate /etc/ssl/certs/local.network.crt;
ssl_certificate_key /etc/ssl/private/local.network.key;
```

```
server {
    listen 5265 ssl;
    server_name sync.notesnook.local.network;
    
    # ...
}
```

#### [`docker-compose.yaml`](https://github.com/XP1/Notesnook-QNAP-guide/blob/main/src/Docker/Nginx/docker-compose.yaml)

Replace the certificate with your domain info.

```
- /share/CACHEDEV1_DATA/Container/Docker/Nginx/ssl/certs/local.network.crt:/etc/ssl/certs/local.network.crt:ro
- /share/CACHEDEV1_DATA/Container/Docker/Nginx/ssl/private/local.network.key:/etc/ssl/private/local.network.key:ro
```

## QNAP Container Station

### Installation

Install Notesnook.

Container Station > Applications > Create > Upload > Local QNAP Device > Select YML file > Apply.

![QNAP Container Station - Upload from local QNAP device.png](https://github.com/XP1/Notesnook-QNAP-guide/blob/main/images/QNAP%20Container%20Station%20-%20Upload%20from%20local%20QNAP%20device.png?raw=true)

* Application name: notesnook
* Create.

![QNAP Container Station - Create application.png](https://github.com/XP1/Notesnook-QNAP-guide/blob/main/images/QNAP%20Container%20Station%20-%20Create%20application.png?raw=true)

Repeat for Nginx.

* Application name: nginx
* Create.

### Container status

Select the "notesnook" application, and check if the 3 containers have exited 0 successfully:

* validate
* initiate-rs0
* setup-s3

"initiate-rs0" may suffer from a race condition and exit 1. Just start the container manually and look at the "Logs" tab.

![QNAP Container Station - initiate-rs0 exit fail.png](https://github.com/XP1/Notesnook-QNAP-guide/blob/main/images/QNAP%20Container%20Station%20-%20initiate-rs0%20exit%20fail.png?raw=true)

After that, check "notesnook-db" "Logs" tab to confirm that the database has initialized correctly.

Check "identity-server" and other containers if they need to start manually.

These containers should be running:

* autoheal
* identity-server
* monograph-server
* notesnook-db
* notesnook-s3
* notesnook-server
* sse-server

### Web service status

Each one should return "Healthy".

```shell
# Check localhost.
curl http://localhost:5264/health
curl http://localhost:8264/health
curl http://localhost:7264/health

# Check internal IP.
curl http://10.0.1.1:5264/health
curl http://10.0.1.1:8264/health
curl http://10.0.1.1:7264/health

# Check Nginx HTTPS reverse proxy.
curl https://sync.notesnook.local.network:5265/health
curl https://auth.notesnook.local.network:5265/health
curl https://events.notesnook.local.network:5265/health
curl https://monograph.notesnook.local.network:5265
curl https://s3.notesnook.local.network:5265
```

## Client config

* Web app: https://app.notesnook.com/login
* Click "Configure" at the bottom of the web app or Settings > Servers in the desktop app.
* Enter the servers:

```
https://sync.notesnook.local.network:5265
https://auth.notesnook.local.network:5265
https://events.notesnook.local.network:5265
https://monograph.notesnook.local.network:5265
```
All servers must be HTTPS.

* Test connection > Save.

![Notesnook - Servers.png](https://github.com/XP1/Notesnook-QNAP-guide/blob/main/images/Notesnook%20-%20Servers.png?raw=true)

## Create account

If your email server is not working or if you don't want email authentication, you must change the 2FA method to TOTP immediately. Otherwise, you will not be able to login again.

Settings > Authentication > Change 2FA method: Change > Setup using an authenticator app > Continue...

View recovery codes and save them.