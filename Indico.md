# Indico Conference Tool

Open-source all-in-one event management tool developed by the people at CERN

Links to Indico: [Repo](https://github.com/indico/indico.git) | [Documentation](https://docs.getindico.io/en/latest/) | [Sandbox](https://sandbox.getindico.io)

## Quick Start

Step-by-step instructions for setting up the [Indico Docker container](https://github.com/indico/indico-containers) fitted with Gmail as a SMTP email service. Currently tested for Ubuntu 22.04.

> Alternatively, [Mailgun](https://www.mailgun.com/pricing/) provides 100 emails/day in their free plan, along with a bunch of other neat features like usage statistics and APIs. Instructions for setting up SMTP using Mailgun are not detailed below, but Mailgun provides a [guide](https://help.mailgun.com/hc/en-us/articles/203380100-Where-can-I-find-my-API-keys-and-SMTP-credentials) for getting API keys for SMTP service.

### Requirements

| Software | Package Name | Version | Notes |
| ------------- | ------------- | ------------- | ------------- |
| Ubuntu | `N/A` | `22.04` | Operating System (OS) |
| Docker | `docker.io` | `latest` | Containerization |
| [Docker Compose](https://docs.docker.com/compose/install/linux/) | `docker-compose-plugin` | `latest` | Container Orchestration |
| [nginx](https://nginx.org) | `nginx` | `latest` | Proxy/Reverse Proxy |

#### File Location Setup:
- `/opt/indico`: Indico Directory
- `/opt/nginx`: NGINX Files Directory

### 1. DNS Setup

If you expect your main domain name to point to the Indico conference tool, then all you need is an A record to forward @ traffic to the IP address of your Ubuntu machine.

Otherwise, use a subdomain to host the Indico tool. This can be done with an A record to forward Indico traffic to your Ubuntu machine.

![image](https://github.com/user-attachments/assets/d0aed73b-f491-41b3-ace3-44115bb82a6c)

### 2. Install Dependencies

```sh
# Docker repo keyring
sudo apt-get -y update && sudo apt-get -y install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add Docker repo to apt sources
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get -y update

sudo apt-get install -y git nginx docker.io docker-compose-plugin
```

### 3. Download Files

```sh
mkdir /opt/indico && cd /opt/indico
git clone https://github.com/indico/indico-containers.git
cd indico-containers/indico-prod
```

### 4. Configure `indico.conf` & Set Up SMTP Email Service

As per Indico Container's [quickstart](https://github.com/indico/indico-containers):

Set a `SECRET_KEY` in the [`indico-prod/indico.conf`](https://github.com/indico/indico-containers/blob/master/indico-prod/indico.conf) file. You can generate one by running:

```sh
python3 -c 'import os; print(os.urandom(32))'
```
Set `SMTP_SERVER`, `SMTP_LOGIN`, `SMTP_PASSWORD`, and `SMTP_USE_TLS` in the [`indico-prod/indico.conf`](https://github.com/indico/indico-containers/blob/master/indico-prod/indico.conf) file. Using Gmail as an SMTP server requires an active `@gmail.com` account with Two-Factor Authentication enabled and an [App Password](https://support.google.com/accounts/answer/185833?sjid=2708367260131317948-AP) set up for signing in [[1]](#1).

The resulting password is a 16 letter/digit passcode that is set directly into `SMTP_PASSWORD`. The `@gmail.com` account that this passcode is for is set into `SMTP_LOGIN`.

| Variable | Value |
| ------------- | ------------- |
| `SMTP_SERVER` | ('smtp.gmail.com', 587) |
| `SMTP_LOGIN` | 'fakeaccount<span>@</span>gmail.com' |
| `SMTP_PASSWORD` | 'abcd efgh ijkl mnop' |
| `SMTP_USE_TLS` | True |

Checkout more `indico.conf` settings in the [Indico Docs](https://docs.getindico.io/en/latest/config/settings/).

### 5. Configure NGINX

Create the NGINX config file `nginx.conf`, along with system links to the NGINX `sites-available` and `sites-enabled` folders

- You can either keep a copy of your NGINX configuration file in both `/etc/nginx/sites-available` and `/etc/nginx/sites-enabled` or create a system link to your config file within `sites-available`/`sites-enabled`. It will be easier to create system links.

```sh
mkdir /opt/nginx
touch /opt/nginx/nginx.conf
sudo ln -s /opt/nginx/nginx.conf /etc/nginx/sites-available
sudo ln -s /opt/nginx/nginx.conf /etc/nginx/sites-enabled

# Leftover from default NGINX install
sudo unlink /etc/nginx/sites-enabled/default
```

- If you're using your main domain name for Indico tool traffic, you only need to set up one server block within `nginx.conf` to point to Indico's web container at `localhost:9090`. Replace `YOUR_HOST_NAME` with your domain host name

    ```conf
    server {
        server_name YOUR_HOST_NAME;
        location / {
            proxy_set_header X-Forwarded-Host $http_host;
            proxy_pass http://localhost:9090;
        }
    }
    ```

- If you're using a subdomain, you need to set up a separate server block from your main domain's server block to point to the Indico web container. Below will route all `indico` subdomain traffic to Indico.

    ```conf
    server {
        server_name YOUR_HOST_NAME;
        ...
    }
    server {
        server_name indico.YOUR_HOST_NAME;
        location / {
            proxy_set_header X-Forwarded-Host $http_host;
            proxy_pass http://localhost:9090;
        }
    }
    ```

### 6. Certbot

So long as your DNS settings are correct, Certbot will handle all the NGINX routing for your domains' certificate traffic for HTTPS.

```sh
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d <YOUR-HOST-NAME>
sudo certbot --nginx -d indico.<YOUR-HOST-NAME>
sudo nginx -s reload
```

## Development

## References
<a id="1">[1]</a> https://talk.getindico.io/t/issues-using-gmails-smtp-server-google-reduced-access-to-third-party-apps/3060