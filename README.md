# 📊 System Monitoring using Prometheus & Grafana

## 🌟 Project Description
This project demonstrates **basic system monitoring and observability** using **Prometheus** and **Grafana**.  
The objective is to monitor **CPU usage, Memory usage, and Disk usage** of a Linux system and visualize them through dashboards.

This task helps an intern understand:
- What monitoring is
- How metrics work
- Why observability is important in DevOps

---

## 🧰 Tools & Technologies
- **Prometheus** – Time-series metrics collection
- **Grafana** – Visualization and dashboards
- **Node Exporter** – Exposes system-level metrics
- **Linux (Ubuntu)** – Monitoring target system

---

## 🏗️ Architecture Diagram


+----------------+
| Linux System |
+----------------+
|
v
+----------------+
| Node Exporter | :9100
+----------------+
|
v
+----------------+
| Prometheus | :9090
+----------------+
|
v
+----------------+
| Grafana | :3000
+----------------+






---

## ⚙️ Installation & Configuration

### 🔹 Step 1: Install Prometheus


cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v3.8.1/prometheus-3.8.1.linux-amd64.tar.gz


Step 2 — Extract

tar -xvf prometheus-3.8.1.linux-amd64.tar.gz
cd prometheus-3.8.1.linux-amd64


Step 3 — Run
./prometheus --config.file=prometheus.yml





🔹 STEP 3: Configure Prometheus to Scrape Metrics
Edit Prometheus config:
nano /etc/prometheus/prometheus.yml

Add this under scrape_configs:
 - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]

Restart Prometheus:
./prometheus --config.file=prometheus.yml

✅ Prometheus is now collecting system metrics






Access Prometheus:

http://localhost:9090




🔹 Step 2: Install Node Exporter
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/latest/download/node_exporter-1.8.1.linux-amd64.tar.gz
tar -xvf node_exporter-1.8.1.linux-amd64.tar.gz
cd node_exporter-1.8.1.linux-amd64
nohup ./node_exporter > node_exporter.log 2>&1 &



✅ METHOD 1: Run Node Exporter as a systemd Service (BEST PRACTICE)
🔹 Step 1: Create node_exporter user (security best practice)
sudo useradd --no-create-home --shell /usr/sbin/nologin node_exporter





🔹 Step 2: Move binary (if not already done)
sudo mv node_exporter /usr/local/bin/
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter




🔹 Step 3: Create systemd service file
sudo nano /etc/systemd/system/node_exporter.service


Paste this 👇

[Unit]
Description=Prometheus Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target



🔹 Step 4: Reload systemd & start service
sudo systemctl daemon-reload
sudo systemctl start node_exporter
sudo systemctl enable node_exporter

🔹 Step 5: Check status
sudo systemctl status node_exporter








🔹 Step 3: Configure Prometheus

Edit prometheus.yml:

scrape_configs:
  - job_name: "node_exporter"
    static_configs:
      - targets: ["localhost:9100"]


Restart Prometheus after saving.





🔹 Step 4: Install Grafana
sudo apt update
sudo apt install -y grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server


Access Grafana:

http://localhost:3000


Default Login:

Username: admin
Password: admin

🔹 Step 5: Connect Prometheus to Grafana

Open Grafana → Settings → Data Sources

Click Add data source

Select Prometheus

Set URL: http://localhost:9090

Click Save & Test

📈 Dashboard Setup
Import Ready-Made Dashboard

Go to Grafana → + → Import

Use Dashboard ID: 1860

Select Prometheus as data source

Click Import

📊 Dashboard includes:

CPU Usage

Memory Usage

Disk Usage

Network Metrics



