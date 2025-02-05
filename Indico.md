# Indico Conference Tool

Open-source all-in-one event management tool developed by the people at CERN

Links to Indico: [Repo](https://github.com/indico/indico.git) | [Documentation](https://docs.getindico.io/en/latest/) | [Sandbox](https://sandbox.getindico.io)

## Quick Start

Step-by-step instructions for setting up the [Indico Docker container](https://github.com/indico/indico-containers) fitted with Gmail as a SMTP email service. Currently tested for Ubuntu 22.04.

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

### DNS Setup

If you expect your main domain name to point to the Indico conference tool, then all you need is an A record to forward @ traffic to the IP address of your Ubuntu machine.

Otherwise, use a subdomain to host the Indico tool. This can be done with an A record to forward Indico traffic to your Ubuntu machine.

![image](https://github.com/user-attachments/assets/d0aed73b-f491-41b3-ace3-44115bb82a6c)

### Install Dependencies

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

### Download Files

```sh
mkdir /opt/indico && cd /opt/indico
git clone https://github.com/indico/indico-containers.git
cd indico-containers/indico-prod
```

### Configure `indico.conf` & Set Up SMTP Email Service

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

### Configure NGINX

```sh

```

### Certbot

## Development

## References
<a id="1">[1]</a> https://talk.getindico.io/t/issues-using-gmails-smtp-server-google-reduced-access-to-third-party-apps/3060