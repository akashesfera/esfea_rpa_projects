 vHere's the complete step-by-step guide to run AutomationEdge on GitHub Codespaces with a Linux UI.

---

## Phase 1 — Set Up Codespaces with Desktop UI

**Step 1:** In your GitHub repo, create this file:
`.devcontainer/devcontainer.json`

```json
{
  "image": "mcr.microsoft.com/devcontainers/universal:2",
  "features": {
    "ghcr.io/devcontainers/features/desktop-lite:1": {
      "password": "vscode",
      "webPort": "6080"
    }
  },
  "forwardPorts": [6080, 8080, 8161, 61616],
  "portsAttributes": {
    "6080": { "label": "Linux Desktop" },
    "8080": { "label": "AutomationEdge UI" },
    "8161": { "label": "ActiveMQ Console" }
  }
}
```

**Step 2:** Open Codespace → in the **Ports** tab, open port **6080** in browser. Login password: `vscode`

---

## Phase 2 — Install Java 21

Run these in the Codespaces terminal:

```bash
# Install Eclipse Temurin Java 21
wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo apt-key add -
echo "deb https://packages.adoptium.net/artifactory/deb $(awk -F= '/^VERSION_CODENAME/{print$2}' /etc/os-release) main" \
  | sudo tee /etc/apt/sources.list.d/adoptium.list

sudo apt-get update
sudo apt-get install -y temurin-21-jre

# Verify
java --version
```

Expected output:
```
openjdk version "21.0.x" ...
OpenJDK Runtime Environment Temurin-21.0.x
```

Set environment variable:
```bash
export JRE_HOME=$(dirname $(dirname $(readlink -f $(which java))))
echo "export JRE_HOME=$JRE_HOME" >> ~/.bashrc
echo "export PATH=$JRE_HOME/bin:$PATH" >> ~/.bashrc
source ~/.bashrc
```

---

## Phase 3 — Install PostgreSQL

```bash
sudo apt-get install -y postgresql postgresql-contrib

# Start PostgreSQL
sudo service postgresql start

# Create AE database and user
sudo -u postgres psql <<EOF
CREATE DATABASE vae;
CREATE USER ae_app_user WITH PASSWORD 'yourpassword';
GRANT ALL PRIVILEGES ON DATABASE vae TO ae_app_user;
EOF
```

---

## Phase 4 — Install Apache ActiveMQ

```bash
cd /home/user
wget https://downloads.apache.org/activemq/6.1.8/apache-activemq-6.1.8-bin.tar.gz
tar -xzf apache-activemq-6.1.8-bin.tar.gz
mv apache-activemq-6.1.8 activemq

# Start ActiveMQ
cd activemq/bin
./activemq start

# Verify it's running
./activemq status
```

ActiveMQ console will be available at port **8161** (admin/admin by default).

---

## Phase 5 — Install Apache Tomcat

```bash
cd /home/user
wget https://downloads.apache.org/tomcat/tomcat-11/v11.0.0/bin/apache-tomcat-11.0.0.tar.gz
tar -xzf apache-tomcat-11.0.0.tar.gz
mv apache-tomcat-11.0.0 tomcat

# Set memory settings for AE
echo 'export JAVA_OPTS="-Xms1024m -Xmx2048m"' >> /home/user/tomcat/bin/setenv.sh
chmod +x /home/user/tomcat/bin/setenv.sh
```

---

## Phase 6 — Deploy AutomationEdge

```bash
# Download AE package from AutomationEdge portal (you need a license)
# Place the .war file in Tomcat webapps
cp AutomationEdge.war /home/user/tomcat/webapps/

# Start Tomcat
/home/user/tomcat/bin/startup.sh

# Watch logs
tail -f /home/user/tomcat/logs/catalina.out
```

---

## Phase 7 — Access the UI

- **Linux Desktop** → open port `6080` in Codespaces Ports tab → open browser inside it → go to `http://localhost:8080/AutomationEdge`
- **Or directly** → forward port `8080` and open it from Codespaces Ports tab in your local browser

---

## ⚠️ Important Notes

| Thing | Note |
|---|---|
| AE License | You need a valid license from AutomationEdge to deploy |
| RAM | Upgrade Codespace to **8-core machine** (AE needs 8GB RAM minimum) |
| Persistence | Codespaces reset — use a database backup strategy |
| Download | Get AE package from [automationedge.com](https://automationedge.com) portal after login |

Do you have an AE license/installer already, or are you evaluating it first?
