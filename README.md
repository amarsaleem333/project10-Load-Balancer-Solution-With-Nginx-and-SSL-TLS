# project10-Load-Balancer-Solution-With-Nginx-and-SSL-TLS

<img width="1024" height="500" alt="image" src="https://github.com/user-attachments/assets/f510be25-0749-440a-878a-d4289fbbb6a6" />


# 🚀 High-Availability Web Architecture with Nginx Load Balancer, SSL, and Centralized Database

This repository details the deployment of a resilient, multi-server web architecture using **Nginx** as a Layer 7 Load Balancer, **Apache/PHP** web servers, a centralized **MySQL** database, **DuckDNS** for dynamic DNS, and **Certbot (Let's Encrypt)** for automated SSL/TLS termination.

---

## 📐 Network & Architecture Overview

* **Load Balancer (Nginx):** Ubuntu Instance (`172.31.21.62` / Public Elastic IP: `34.237.238.72`)
* **Web Server 1 (Web1):** Apache/PHP RHEL Instance (`172.31.23.26`)
* **Web Server 2 (Web2):** Apache/PHP RHEL Instance (`172.31.23.88`)
* **Central Database:** MySQL Database Cluster
* **Domain Name:** `project10devop.duckdns.org`
* **Security:** HTTPS via Let's Encrypt SSL/TLS Certificate

---

## 📑 Setup & Implementation Steps

### Step 1: DNS & Elastic IP Configuration (DuckDNS)
1. Allocate an **Elastic IP** in AWS EC2 and attach it to your Nginx Load Balancer instance.
2. Register/log in to [DuckDNS](https://www.duckdns.org/).
3. Map your subdomain (`project10devop.duckdns.org`) to point directly to your Elastic IP (`34.237.238.72`).
4. Verify local resolution on the Load Balancer server:
   ```bash
   nslookup project10devop.duckdns.org

Step 2: Configure Local Host Name Resolution
Map Web1 and Web2 hostnames locally on the Load Balancer to streamline configuration:

sudo vi /etc/hosts

Add the following lines to /etc/hosts:

172.31.23.26 Web1
172.31.23.88 Web2

Step 3: Configure Nginx Load Balancer
Edit the main Nginx configuration file:

sudo nano /etc/nginx/nginx.conf

Add the upstream group and proxy parameters inside your HTTP block:

upstream myproject {
    server 172.31.23.26 weight=5;
    server 172.31.23.88 weight=5;
}

server {
    listen 80;
    server_name project10devop.duckdns.org;

    location / {
        proxy_pass http://myproject;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}


Validate and reload Nginx:

sudo nginx -t
sudo systemctl reload nginx

Step 4: Install Certbot & Configure SSL/TLS
1-Ensure snapd is up to date and install Certbot:

sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot

2-Request and apply the SSL certificate automatically to Nginx:

sudo certbot --nginx

3-Follow the interactive prompt:

Enter your email address.

Accept the Terms of Service.

Select project10devop.duckdns.org.


Step 5: Automate SSL Certificate Auto-Renewal
1-Test the renewal process with a dry run:

sudo certbot renew --dry-run

2-Add a cron job to automatically check and renew the certificate twice daily:

crontab -e

Insert the following line:

0 */12 * * * /usr/bin/certbot renew --quiet --post-hook "systemctl reload nginx"

Workarounds & Troubleshooting Notes
1. ping Timeout / 100% Packet Loss to Web Servers
Issue: Executing ping -c 2 Web1 or ping -c 2 Web2 shows 100% packet loss.

Cause: AWS EC2 Security Groups block ICMP (Ping) traffic by default.

Workaround:

ICMP blocking does not affect HTTP/HTTPS web traffic on TCP port 80/443.

Verify direct HTTP endpoint connectivity using curl instead of ping:

curl -I [http://172.31.23.26](http://172.31.23.26)
curl -I [http://172.31.23.88](http://172.31.23.88)


2. DuckDNS Update IP Error: ip address was already X.X.X.X not updated
Issue: DuckDNS portal shows an alert banner stating error: ip address for project10devop.duckdns.org was already 34.237.238.72 not updated.

Cause: DuckDNS API prevents redundant update requests if the IP provided matches the existing record.

Workaround:

This is an informational status message rather than a critical system failure.

Confirm DNS resolution using terminal commands:

nslookup project10devop.duckdns.org

If the resolved IP matches your AWS Elastic IP, no action is required.

3. Certbot Command Not Found
Issue: Running sudo certbot --nginx returns sudo: certbot: command not found.

Cause: The Certbot executable path is not linked within the default PATH directories.

Workaround:

Create a symbolic link manually after installing via snap:

sudo ln -s /snap/bin/certbot /usr/bin/certbot

4. MySQL Terminal Exit / Unresponsive Prompt
Issue: MySQL client command line becomes unresponsive or requires a forced exit.

Workaround:

Use standard escape sequences or force disconnect via:

EXIT;


If locked, terminate the session using Ctrl + C or kill the active process from another shell:

sudo killall -9 mysql

Verification & Results
Access the web interface via HTTPS: https://project10devop.duckdns.org/admin_tooling.php.

Confirm the SSL Padlock indicator is active in the browser address bar.

Authenticate using database credentials to verify access to the StegTechHub Tooling Portal.









