## 1. System Preparation

Update package lists and install basic dependencies.
```
sudo apt-get update
sudo apt-get install ca-certificates curl
```
These packages are required to securely download packages and interact with HTTPS repositories.

## 2. Install Docker Engine
### 2.1 Add Docker Repository Key
```
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```
This adds Docker’s official GPG key for package verification.

### 2.2 Add Docker Repository
```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Update package lists again:
```
sudo apt-get update
```
### 2.3 Install Docker Packages
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Verify Docker service:
```
sudo systemctl status docker
```
## Deployment: Vaultwarden + Nginx Reverse Proxy

## 8.1 Create Project Directory
```
mkdir vaultwarden-nginx
cd vaultwarden-nginx
```
Create directories:
```
mkdir vw-data
mkdir certs
```
Directory structure:
```
vaultwarden-nginx/
 ├── docker-compose.yml
 ├── nginx.conf
 ├── vw-data/
 └── certs/
```
8.2 Create Docker Compose Configuration
```
nano docker-compose.yml

```
paste this :
```                                                                   
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      DOMAIN: "https://vault.local"
      ADMIN_TOKEN: "change_this_to_a_long_random_password"
    volumes:
      - ./vw-data:/data
    expose:
      - 80

  nginx:
    image: nginx:latest
    container_name: vaultwarden-nginx
    restart: unless-stopped
    ports:
      - 80:80
      - 443:443
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./certs:/etc/nginx/certs

```

Create Nginx Configuration

```
nano nginx.conf
```

events {}

http {

    server {
        listen 80;
        server_name vault.local;

        location / {
            proxy_pass http://vaultwarden:80;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;

            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }

    server {
        listen 443 ssl;
        server_name vault.local;

        ssl_certificate /etc/nginx/certs/vault.crt;
        ssl_certificate_key /etc/nginx/certs/vault.key;

        location / {
            proxy_pass http://vaultwarden:80;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;

            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }
}


Generate Self-Signed SSL Certificate

Created SSL certificate using OpenSSL.
```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout certs/vault.key \
-out certs/vault.crt
```
Start Vaultwarden Stack

Start containers:
```
sudo docker compose up -d
```
Verify running containers:
```
sudo docker ps
```