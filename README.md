# Apache-Tomcat-Deployment-on-RHEL-9 with SELinux and Firewall
 This project demonstrates the deployment and management of Apache Tomcat 10.1 on Red Hat Enterprise Linux (RHEL) 9. The implementation follows enterprise Linux administration best practices, including Java installation, service account creation, systemd integration, firewall configuration, SELinux validation, and service troubleshooting.

---
## Architecture Overview


<img width="2547" height="2268" alt="Architecture Overview" src="https://github.com/user-attachments/assets/4c051f29-0b9e-4ec3-857d-7a5d7c1a1d75" />







---
##  Objectives

- Install OpenJDK 17
- Download and verify Apache Tomcat
- Create a dedicated Tomcat service account
- Deploy Tomcat under `/opt/tomcat`
- Configure Tomcat as a systemd service
- Configure FirewallD access
- Validate Tomcat functionality
- Troubleshoot startup and connectivity issues

---

## Prerequisites

- RHEL 9 server or virtual machine
- Root or sudo privileges
- Internet connectivity
- Firewalld installed and running
- SELinux enabled
- Access to Red Hat repositories

---

## Deployment Steps

## Verify System Prerequisites

**Purpose:** Confirm the system is ready for deployment.

```bash
cat /etc/redhat-release                   # Display operating system version

whoami                                    # Verify current user

sudo -v                                   # Verify sudo access

hostname -f                               # Display fully qualified hostname

ip -br addr                               # Display assigned IP addresses

sudo dnf repolist                         # Confirm repositories are available
```

**Expected Result:** Repositories, networking, and administrative access are available.

---

## Step 1: Update the System

**Purpose:** Install all available system updates.

```bash
sudo dnf update -y                        # Update installed packages

sudo dnf install -y curl tar gzip firewalld policycoreutils-python-utils  # Install required utilities
```

**Expected Result:** System packages are current and dependencies are installed.

---

## Step 2: Install Java OpenJDK 17

**Purpose:** Apache Tomcat requires a supported Java runtime.

```bash
sudo dnf install -y java-17-openjdk-headless    # Install Java runtime

java -version                                   # Verify Java installation

readlink -f $(command -v java)                  # Display Java executable path
```

**Expected Result:** Java 17 is installed successfully.

---

## Step 3: Create Tomcat Service Account

**Purpose:** Run Tomcat as a dedicated non-root user.

```bash
sudo groupadd --system tomcat                   # Create Tomcat system group

sudo useradd --system --gid tomcat --home-dir /opt/tomcat --shell /sbin/nologin tomcat   # Create service account

id tomcat                                       # Verify account creation
```

**Expected Result:** Tomcat user and group are created.

---

## Step 4: Select the latest available tomcat 10.1.x release

https://tomcat.apache.org/download-10.cgi 

https://downloads.apache.org/tomcat/tomcat-10/ 



## Step 5: Download Apache Tomcat

**Purpose:** Download the Apache Tomcat installation package.

```bash
export TOMCAT_VERSION=10.1.39                  # Define Tomcat version

cd /tmp                                        # Move to temporary directory

curl -fLO "https://downloads.apache.org/tomcat/tomcat-10/v${TOMCAT_VERSION}/bin/apache-tomcat-${TOMCAT_VERSION}.tar.gz"   # Download Tomcat package

curl -fLO "https://downloads.apache.org/tomcat/tomcat-10/v${TOMCAT_VERSION}/bin/apache-tomcat-${TOMCAT_VERSION}.tar.gz.sha512"   # Download checksum file
```

**Expected Result:** Tomcat archive and checksum file are downloaded.

---

## Step 5.1: Verify Download Integrity

**Purpose:** Validate file integrity before installation.

```bash
sha512sum apache-tomcat-${TOMCAT_VERSION}.tar.gz    # Generate local checksum

cat apache-tomcat-${TOMCAT_VERSION}.tar.gz.sha512   # Display official checksum
```

**Expected Result:** Generated checksum matches the official checksum.

---

## Step 6: Install Apache Tomcat and Assign permissions

**Purpose:** Extract Tomcat and prepare the installation directory.

```bash
sudo mkdir -p /opt/tomcat                                    # Create installation directory

sudo tar -xzf apache-tomcat-${TOMCAT_VERSION}.tar.gz -C /opt/tomcat   # Extract Tomcat archive

sudo ln -sfn /opt/tomcat/apache-tomcat-${TOMCAT_VERSION} /opt/tomcat/current   # Create current version symlink

sudo chown -R root:tomcat /opt/tomcat/apache-tomcat-${TOMCAT_VERSION}   # Set ownership

sudo chmod -R g+rX /opt/tomcat/apache-tomcat-${TOMCAT_VERSION}           # Assign permissions
```

**Expected Result:** Tomcat is installed under `/opt/tomcat`.

---

## Step 6.1: Create Runtime Directories

**Purpose:** Separate runtime data from application files.

```bash
sudo mkdir -p /var/lib/tomcat/logs           # Create log directory

sudo mkdir -p /var/lib/tomcat/temp           # Create temporary directory

sudo mkdir -p /var/lib/tomcat/work           # Create work directory

sudo chown -R tomcat:tomcat /var/lib/tomcat  # Assign ownership

ls -ld /var/lib/tomcat/*                     # Verify permissions
```

**Expected Result:** Runtime directories are created and writable.

---

## Step 7: Create the Systemd Service

**Purpose:** Manage Tomcat as a Linux service.

```bash
sudo vi /etc/systemd/system/tomcat.service   # Create Tomcat service unit
```

Add:

```ini
[Unit]
Description=Apache Tomcat
After=network.target

[Service] 
Type=simple 
User=tomcat 
Group=tomcat 
Environment=CATALINA_HOME=/opt/tomcat/current 
Environment=CATALINA_BASE=/opt/tomcat/current 
Environment=CATALINA_TMPDIR=/var/lib/tomcat/temp 
Environment=JAVA_OPTS=-Djava.awt.headless=true 
ExecStart=/usr/bin/java -Djava.util.logging.config.file=/opt/tomcat/current/conf/logging.properties 
Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager -Dcatalina.base=/opt/tomcat/current 
Dcatalina.home=/opt/tomcat/current -Djava.io.tmpdir=/var/lib/tomcat/temp -classpath 
/opt/tomcat/current/bin/bootstrap.jar:/opt/tomcat/current/bin/tomcat-juli.jar 
org.apache.catalina.startup.Bootstrap start 
ExecStop=/usr/bin/java -Dcatalina.base=/opt/tomcat/current -Dcatalina.home=/opt/tomcat/current 
classpath /opt/tomcat/current/bin/bootstrap.jar:/opt/tomcat/current/bin/tomcat-juli.jar 
org.apache.catalina.startup.Bootstrap stop 
Restart=on-failure 
RestartSec=5 
SuccessExitStatus=143 
[Install] 
WantedBy=multi-user.target 
EOF 
```

Reload systemd:

```bash
sudo systemctl daemon-reload                # Reload service definitions
```

**Expected Result:** Systemd recognizes the Tomcat service.

---

## Step 8: Configure Tomcat Runtime Directories

**Purpose:** Redirect runtime files to dedicated locations.

```bash
sudo sed -i 's|directory="logs"|directory="/var/lib/tomcat/logs"|g' /opt/tomcat/current/conf/server.xml   # Redirect logs directory

sudo rmdir /opt/tomcat/current/logs          # Remove default logs directory

sudo ln -s /var/lib/tomcat/logs /opt/tomcat/current/logs   # Create logs symlink

sudo rm -rf /opt/tomcat/current/temp         # Remove default temp directory

sudo rm -rf /opt/tomcat/current/work         # Remove default work directory

sudo ln -s /var/lib/tomcat/temp /opt/tomcat/current/temp   # Create temp symlink

sudo ln -s /var/lib/tomcat/work /opt/tomcat/current/work   # Create work symlink
```

**Expected Result:** Runtime data is stored under `/var/lib/tomcat`.


## Step 9: Start and Enable Tomcat and verify port is listening

**Purpose:** Start Tomcat and enable it at boot.

```bash
sudo systemctl enable --now tomcat          # Enable and start service

sudo systemctl status tomcat --no-pager     # Verify service status

sudo journalctl -u tomcat -n 50 --no-pager  # Review recent logs

sudo ss -lntp | grep :8080                  # Verify listening port

curl -I http://127.0.0.1:8080              # Test local HTTP response
```

**Expected Result**: Service is active (running) and Port 8080 is listening and returns HTTP headers.

---

## Step 10: Configure FirewallD

**Purpose:** Allow remote access to Tomcat.

```bash
sudo systemctl is-active firewalld          # Verify firewall service

sudo firewall-cmd --get-active-zones        # Display firewall zones

sudo firewall-cmd --permanent --add-port=8080/tcp   # Open Tomcat port

sudo firewall-cmd --reload                  # Apply changes

sudo firewall-cmd --list-ports              # Verify firewall configuration
```

**Expected Result:** Port 8080/tcp is allowed.

---

## Step 11: Verify SELinux Status

**Purpose:** Confirm SELinux is not blocking Tomcat.

```bash
getenforce                                  # Display SELinux mode

sudo ausearch -m AVC,USER_AVC -ts recent    # Search for SELinux denials

sudo journalctl -u tomcat -n 100 --no-pager # Review Tomcat logs
```

**Expected Result:** SELinux remains in Enforcing mode without denials.

---

## Step 12: Validate Browser Access

**Purpose:** Confirm Tomcat is accessible remotely.

```bash
hostname -I                                 # Display server IP address

curl -I http://SERVER_IP:8080               # Test remote connectivity
```

Open a browser and navigate to:

```text
http://SERVER_IP:8080
```

**Expected Result:**
- Apache Tomcat welcome page loads successfully
- Service responds to HTTP requests
- Remote access is functional

---

## ✅ Validation Checklist- Use these to confirm Apache Tomcat has been successfully deployed

-  Java 17 installed
-  Tomcat user created
-  Tomcat package downloaded
-  Checksum verified
-  Tomcat extracted successfully
-  Runtime directories configured
-  Systemd service created
-  Tomcat service running
-  Port 8080 listening
-  Firewall configured
-  SELinux verified
-  Browser access successful

---

## 🛠 Troubleshooting

### Tomcat Service Fails to Start

```bash
sudo systemctl status tomcat

sudo journalctl -xeu tomcat
```

### Verify Java Installation

```bash
java -version

echo $JAVA_HOME
```

### Check Listening Port

```bash
sudo ss -lntp | grep :8080
```

### Verify Runtime Directory Permissions

```bash
ls -ld /var/lib/tomcat/*

sudo chown -R tomcat:tomcat /var/lib/tomcat
```

### Firewall Issues

```bash
sudo firewall-cmd --list-ports

sudo firewall-cmd --list-all
```

### SELinux Issues

```bash
sudo ausearch -m AVC,USER_AVC -ts recent

getenforce
```

---

## 🧠 Skills Demonstrated

- Red Hat Enterprise Linux 9 Administration
- Apache Tomcat Deployment
- OpenJDK Administration
- Linux User and Group Management
- Systemd Service Configuration
- FirewallD Administration
- SELinux Troubleshooting
- Application Deployment
- Linux Security Best Practices
- Log Analysis and Troubleshooting

---

## 📌 Outcome

Tomcat 10.1 deployed successfully on RHEL 9 with Java 17. Service configured through systemd, automatically starts on boot, passes SELinux validation, and is accessible through FirewallD on port 8080.



