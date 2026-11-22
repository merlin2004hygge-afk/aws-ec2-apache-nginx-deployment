# AWS EC2 Web Server Deployment: Apache HTTPD and Nginx

A hands-on deployment lab using two Amazon Linux EC2 instances in AWS. This project documents EC2 provisioning, SSH access from Windows, Apache HTTPD and Nginx installation, static website deployment, backups, and browser verification.

> **Lab status:** Both web servers were deployed and tested over HTTP. HTTPS/TLS was not configured or verified. Screenshots below are included as deployment evidence.

## 1. Project overview

| Component | Server 1 | Server 2 |
|---|---|---|
| EC2 name | `AmazonLinux-Apache-Server1` | `AmazonLinux-Nginx-Server2` |
| Operating system | Amazon Linux | Amazon Linux |
| Web server | Apache HTTP Server (`httpd`) | Nginx (`nginx`) |
| AWS region | `eu-north-1` (Europe/Stockholm) | `eu-north-1` (Europe/Stockholm) |
| Instance type | `t3.micro` | `t3.micro` |
| Instance ID | `i-006082fdd5acb0bf2` | `i-007a0ded5a4abdfcb` |
| Public IPv4 observed | `16.171.30.70` | `13.53.42.83` |
| Public DNS observed | `ec2-16-171-30-70.eu-north-1.compute.amazonaws.com` | `ec2-13-53-42-83.eu-north-1.compute.amazonaws.com` |
| Website directory | `/var/www/html` | `/usr/share/nginx/html` |
| Website entry file | `index.html` | `index.html` |
| Backup file | `index-v1-backup.html` | `index-default-backup.html` |

Public IPv4 addresses may change after an instance stop/start unless an Elastic IP is assigned. Use the current address shown in the EC2 console.

## 2. Architecture

![Aligned AWS EC2 Apache HTTPD and Nginx deployment architecture](architecture-diagram.png)

The developer connects to each instance over SSH (TCP 22, restricted to My IP). Website visitors access each public website over HTTP (TCP 80). GitHub stores the documentation, screenshots, and copied website source; it is not in the live request path.



```mermaid
flowchart TB
    U[Administrator / Web Browser]
    U -->|SSH TCP 22 - My IP only| A[EC2 Server 1<br/>Amazon Linux]
    U -->|HTTP TCP 80| A
    U -->|SSH TCP 22 - My IP only| N[EC2 Server 2<br/>Amazon Linux]
    U -->|HTTP TCP 80| N
    A --> AH[Apache HTTPD<br/>systemd service: httpd]
    AH --> AR["/var/www/html/index.html"]
    N --> NG[Nginx<br/>systemd service: nginx]
    NG --> NR["/usr/share/nginx/html/index.html"]
```

The two EC2 instances are independent web servers. A browser reaches each through its public IPv4 address or public DNS name. SSH is intended to be restricted to the administrator's IP address; HTTP is publicly accessible for the website demonstration.

## 3. AWS EC2 setup

### 3.1 Launch the instances

For each server:

1. Open **AWS Console → EC2 → Instances → Launch instances**.
2. Set the instance name:
   - `AmazonLinux-Apache-Server1`
   - `AmazonLinux-Nginx-Server2`
3. Select an Amazon Linux AMI.
4. Select instance type `t3.micro`.
5. Create or select a key pair and download its `.pem` file.
6. Configure the security group.
7. Allocate a 30 GiB root volume (as selected in this lab).
8. Launch the instance and wait for **Running** and successful status checks.

The exact AMI release/build and EBS volume type/encryption setting were not recorded in the available lab notes.

### 3.2 Security group inbound rules

| Type | Protocol | Port | Source | Purpose |
|---|---|---:|---|---|
| SSH | TCP | 22 | My IP | Administrator access |
| HTTP | TCP | 80 | `0.0.0.0/0` | Public website |
| HTTPS | TCP | 443 | `0.0.0.0/0` | Reserved for future TLS setup |

Keep SSH restricted to **My IP**. Opening TCP 443 alone does not enable HTTPS; TLS certificates and web-server HTTPS configuration are also required.

## 4. Connect from Windows using SSH

Open PowerShell or Command Prompt and move to the directory containing the downloaded key:

```powershell
cd $HOME\Downloads
```

If SSH reports that the private key permissions are too open, restrict the Apache key's permissions:

```powershell
icacls.exe .\AmazonLinux-Apache-Server1.pem /inheritance:r
icacls.exe .\AmazonLinux-Apache-Server1.pem /grant:r "$($env:USERNAME):(R)"
```

Connect to Server 1:

```powershell
ssh -i .\AmazonLinux-Apache-Server1.pem ec2-user@16.171.30.70
```

Connect to Server 2 (use the exact local PEM filename you downloaded):

```powershell
ssh -i .\AmazonLinux-Nginx-Server2.2.pem ec2-user@13.53.42.83
```

The Amazon Linux login username is `ec2-user`. The public IP and key filename must match the current instance and its launch key pair.

Administrative commands in this lab were run from a root shell. The recommended routine is to remain logged in as `ec2-user` and use `sudo` for administrative tasks:

```bash
sudo -i
```

Exit the root shell:

```bash
exit
```

**Never upload `.pem` files, AWS credentials, or access keys to GitHub.**

## 5. Server 1 — Apache HTTPD

### 5.1 Update packages and install Apache

Run on Server 1:

```bash
dnf update -y
dnf install httpd -y
```

`dnf update -y` updates installed packages. `dnf install httpd -y` installs Apache HTTP Server on Amazon Linux.

### 5.2 Start, enable, and verify Apache

```bash
systemctl start httpd
systemctl enable httpd
systemctl status httpd
```

- `start` starts Apache immediately.
- `enable` configures Apache to start automatically at boot.
- `status` checks the service state.

The lab confirmed Apache as **active (running)**.

### 5.3 Apache document root

The website files were deployed to:

```bash
/var/www/html
```

Navigate and inspect:

```bash
cd /var/www/html
ls -l
```

### 5.4 Create and edit the website

Open the main page:

```bash
vi index.html
```

Useful Vim actions:

| Action | Keys |
|---|---|
| Enter insert mode | `i` |
| Return to command mode | `Esc` |
| Delete all lines | `:%d` then Enter |
| Save and quit | `:wq` then Enter |
| Quit without saving | `:q!` then Enter |

The deployed site was a Dindigul biryani / restaurant-themed static website. The exact complete Apache HTML source was not retained in the chat transcript; copy the actual deployed `index.html` from the instance into the repository if you want the source file included.

### 5.5 Back up Version 1 and deploy Version 2

From `/var/www/html`:

```bash
cp index.html index-v1-backup.html
ls -l
```

Then edit the live page:

```bash
vi index.html
```

Save with `Esc`, `:wq`, and Enter. This preserves the previous version before publishing the updated page.

### 5.6 Verify Apache

```bash
systemctl status httpd
curl http://localhost
```

Open the website in a browser:

```text
http://16.171.30.70
```

The screenshots show the restaurant website served from the Apache instance.

### Apache screenshots

**EC2 instance and status**

![Apache EC2 instance](screenshots/apache-server1-instance.jpg)

**SSH connection details**

![Apache SSH connection details](screenshots/apache-server1-connection.jpg)

**Restaurant website — browser evidence**

![Apache restaurant website](screenshots/apache-server1-website.jpg)

**Additional restaurant website screenshot**

![Apache website screenshot](screenshots/apache-server1-website-version.jpg)

## 6. Server 2 — Nginx

### 6.1 Update packages and install Nginx

Run on Server 2:

```bash
dnf update -y
dnf install nginx -y
```

### 6.2 Start, enable, and verify Nginx

```bash
systemctl start nginx
systemctl enable nginx
systemctl status nginx
```

- `start` starts Nginx immediately.
- `enable` configures Nginx to start automatically at boot.
- `status` checks the service state.

### 6.3 Identify the Nginx document root

Inspect the active Nginx configuration:

```bash
nginx -T | grep 'root '
```

The lab output confirmed:

```text
root /usr/share/nginx/html;
```

Navigate to the document root and inspect its contents:

```bash
cd /usr/share/nginx/html
ls -l
```

The directory contained the default `index.html`, `404.html`, `50x.html`, and Nginx image assets.

### 6.4 Back up the default page

```bash
cp index.html index-default-backup.html
ls -l
```

This preserves the original Nginx welcome page before replacement.

### 6.5 Deploy the restaurant website

Open the index file:

```bash
nano index.html
```

Replace the default Nginx welcome-page HTML with the restaurant website HTML. Save and exit:

1. `Ctrl + O` — write the file.
2. Press `Enter` — confirm the filename.
3. `Ctrl + X` — exit Nano.

Useful Nano shortcuts:

| Action | Shortcut |
|---|---|
| Cut current line | `Ctrl + K` |
| Save | `Ctrl + O`, then Enter |
| Exit | `Ctrl + X` |

`Ctrl + K` cuts one line at a time; repeat it to clear multiple lines.

### 6.6 Verify Nginx

```bash
systemctl status nginx
curl http://localhost
```

Open the website using the current public IP:

```text
http://13.53.42.83
```

The public DNS observed during the lab was:

```text
http://ec2-13-53-42-83.eu-north-1.compute.amazonaws.com
```

The Nginx restaurant website was confirmed loading in the browser.

### Nginx screenshots

**EC2 instance and status**

![Nginx EC2 instance](screenshots/nginx-server2-instance.jpg)

**SSH connection details**

![Nginx SSH connection details](screenshots/nginx-server2-connection.jpg)

**Restaurant website — browser evidence**

![Nginx restaurant website](screenshots/nginx-server2-website.jpg)

## 7. Apache HTTPD vs Nginx

| Task | Apache on Amazon Linux | Nginx on Amazon Linux |
|---|---|---|
| Install | `dnf install httpd -y` | `dnf install nginx -y` |
| Start | `systemctl start httpd` | `systemctl start nginx` |
| Enable at boot | `systemctl enable httpd` | `systemctl enable nginx` |
| Check status | `systemctl status httpd` | `systemctl status nginx` |
| Document root | `/var/www/html` | `/usr/share/nginx/html` |
| Entry file | `index.html` | `index.html` |
| Local test | `curl http://localhost` | `curl http://localhost` |

On Ubuntu, Apache is commonly packaged and managed as `apache2` with `apt`. This project used Amazon Linux, where the package/service is `httpd` and package manager is `dnf`.

## 8. Troubleshooting

### SSH: Permission denied

Check that:
- You are using the correct `.pem` key pair for that instance.
- The username is `ec2-user`.
- The instance is running and status checks have passed.
- Inbound TCP 22 allows your current public IP.
- Windows key-file permissions are restricted if SSH requires it.

### Website does not load

Check the correct service:

```bash
systemctl status httpd
```

or:

```bash
systemctl status nginx
```

Check the local HTTP response:

```bash
curl -I http://localhost
```

Verify inbound TCP 80 in the security group and use the current public IP/DNS in the browser.

### Nginx or Apache default page still appears

Check the correct document root:

```bash
# Apache
cd /var/www/html

# Nginx
cd /usr/share/nginx/html
```

Confirm that the intended `index.html` was saved. Refresh the browser using `Ctrl + F5`.

### HTTPS is not enabled

The security group had a TCP 443 rule, but the websites were tested using `http://`. HTTPS needs TLS certificate provisioning and server configuration. Do not claim HTTPS is enabled until it has been configured and tested.

## 9. GitHub repository structure

```text
aws-ec2-apache-nginx-deployment/
├── README.md
├── .gitignore
├── screenshots/
│   ├── apache-server1-instance.jpg
│   ├── apache-server1-connection.jpg
│   ├── apache-server1-website.jpg
│   ├── apache-server1-website-version.jpg
│   ├── nginx-server2-instance.jpg
│   ├── nginx-server2-connection.jpg
│   └── nginx-server2-website.jpg
├── apache/
│   ├── index.html
│   └── index-v1-backup.html
└── nginx/
    ├── index.html
    └── index-default-backup.html
```

The `apache/` and `nginx/` source files should be copied from the actual servers. They are not fabricated or included as placeholders in this evidence bundle.

### Suggested `.gitignore`

```gitignore
*.pem
*.ppk
.aws/
credentials
.DS_Store
Thumbs.db
.vscode/
```

## 10. Cost and cleanup

When the lab is not in use, stop or terminate EC2 instances as appropriate. Stopping instances may reduce compute charges, but EBS volumes can continue to incur storage charges. Termination can delete instance storage unless data has been backed up. Review EC2 instances and EBS volumes in the AWS console before cleanup.

## 11. Completion checklist

- [x] Created two Amazon Linux EC2 instances.
- [x] Configured SSH and HTTP security-group access.
- [x] Connected to both instances using SSH from Windows.
- [x] Installed and started Apache HTTPD on Server 1.
- [x] Deployed and updated an Apache-hosted static website.
- [x] Backed up the Apache Version 1 HTML file.
- [x] Installed and started Nginx on Server 2.
- [x] Verified the Nginx document root using `nginx -T`.
- [x] Backed up the default Nginx index page.
- [x] Deployed a restaurant-themed website on Nginx.
- [x] Tested both websites over HTTP.
- [x] Added all supplied AWS and browser screenshots to this repository.
- [ ] Copy the exact final deployed HTML source files into the `apache/` and `nginx/` folders.
- [ ] Configure and verify HTTPS/TLS on both servers.

## 12. Learning outcomes

This project provided hands-on experience with AWS EC2 provisioning, Amazon Linux administration, SSH access from Windows using PEM keys, security groups, Apache HTTPD, Nginx, static website deployment, document-root configuration, backups, service management, and deployment verification.
