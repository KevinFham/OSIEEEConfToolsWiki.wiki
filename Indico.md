# Indico Conference Tool

Open-source all-in-one event management tool developed by the people at CERN

Links to Indico: [Repo](https://github.com/indico/indico.git) | [Documentation](https://docs.getindico.io/en/latest/) | [Sandbox](https://sandbox.getindico.io)

## Quick Start

Step-by-step instructions for setting up the [Indico Docker container](https://github.com/indico/indico-containers) fit with SMTP email service using Gmail. Currently tested for Ubuntu 22.04.

#### File Location Setup:
- `/opt/indico`: Indico Directory
- `/opt/nginx`: NGINX Files Directory

### Requirements

| Software | Package Name | Version | Notes |
| ------------- | ------------- | ------------- | ------------- |
| Ubuntu | `N/A` | `22.04` | Operating System (OS) |
| Docker | `docker.io` | `latest` | Containerization |
| [Docker Compose](https://docs.docker.com/compose/install/linux/) | `docker-compose-plugin` | `latest` | Container Orchestration |
| [nginx](https://nginx.org) | `nginx` | `latest` | Proxy/Reverse Proxy |

### DNS Setup

something here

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

### Configure `indico.conf`

https://docs.getindico.io/en/latest/config/settings/#emails
https://talk.getindico.io/t/issues-using-gmails-smtp-server-google-reduced-access-to-third-party-apps/3060

### Configure NGINX

```sh

```


## Development

