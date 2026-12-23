# Prometheus

![alt text](prometheus.svg)

* Prometheus architecture contains master and node components. 
* It basically follows pull model. 
* Server periodically connects to nodes and fetch the metrics. 
* Node Exporter component in the servers are responsible to collect metrics from underlying server.

First let's make the nodes ready with exporters. Let's create 2 EC2 instances of t3.micro.

You can find automation scripts in this repo.

**NOTE: Make sure you are in /home/ec2-user/prometheus directory to run the script**

## Node Exporter (Linux)

First download the node exporter. Take the root access.

```
sudo su -
```
Move to opt directory.

```
cd /opt
```

Download Node exporter.

```
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
```

Extract

```
tar -xf https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
```

Rename

```
mv node_exporter-1.8.2.linux-amd64 node_exporter
```

Create a systemctl service

```
vim /etc/systemd/system/node_exporter.service
```

copy the below content

```
[Unit]
Description=Node Exporter
After=network-online.target

[Service]
Restart=on-failure
ExecStart=/opt/node_exporter/node_exporter

[Install]
WantedBy=multi-user.target
```

Reload the daemon

```
systemctl daemon-reload
```

Enable the service

```
systemctl enable node_exporter
```

Start the service

```
systemctl start node_exporter



==========


12/

# Prometheus & Grafana – AWS EC2 Monitoring Project

## 1. Project Overview

This project monitors two AWS EC2 Linux instances using Prometheus, Node Exporter and Grafana.

### Architecture

```text
             AWS EC2 Environment

  EC2 - Node 1                 EC2 - Node 2
  Node Exporter                Node Exporter
  Port 9100                    Port 9100
       |                            |
       +-------------+--------------+
                     |
                     v
          Monitoring EC2 Instance
              Prometheus
              Port 9090
                     |
             +-------+-------+
             |               |
             v               v
         Grafana         Alertmanager
         Port 3000        Port 9093
             |               |
       Dashboards       Email notifications
```

### EC2 infrastructure

| Component | Details |
|---|---|
| Cloud | AWS |
| Region | us-east-1 |
| Monitoring EC2 | 3.238.38.61 |
| Monitoring private IP | 172.31.14.176 |
| Instance type | t3.small |
| Operating system | Amazon Linux |
| Prometheus | Port 9090 |
| Grafana | Port 3000 |
| Alertmanager | Port 9093 |
| Node Exporter | Port 9100 |

## 2. Components and responsibilities

### Prometheus
- Collects metrics from EC2 instances.
- Stores time-series monitoring data.
- Uses PromQL for queries.
- Evaluates alerting rules.

### Node Exporter
- Installed on monitored Linux EC2 instances.
- Exposes CPU, memory, disk and network metrics.
- Runs on port 9100.

### Grafana
- Visualizes Prometheus metrics.
- Creates monitoring dashboards.
- Displays CPU, memory, disk and network utilization.

### Alertmanager
- Receives alerts from Prometheus.
- Groups and routes alerts.
- Sends notifications through configured receivers.

## 3. Install Node Exporter on both EC2 instances

Perform these steps on Node 1 and Node 2.

### Create a service user

```bash
sudo useradd --no-create-home --shell /sbin/nologin node_exporter
```

### Download Node Exporter

```bash
cd /tmp

wget https://github.com/prometheus/node_exporter/releases/download/v1.10.2/node_exporter-1.10.2.linux-amd64.tar.gz
```

### Extract

```bash
tar -xvf node_exporter-1.10.2.linux-amd64.tar.gz
```

### Copy binary

```bash
sudo cp node_exporter-1.10.2.linux-amd64/node_exporter /usr/local/bin/

sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

### Create systemd service

```bash
sudo vi /etc/systemd/system/node_exporter.service
```

Add:

```ini
[Unit]
Description=Prometheus Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter
Restart=always

[Install]
WantedBy=multi-user.target
```

### Start service

```bash
sudo systemctl daemon-reload

sudo systemctl enable --now node_exporter
```

### Verify

```bash
sudo systemctl status node_exporter --no-pager
```

Check metrics:

```bash
curl http://localhost:9100/metrics
```

Expected: Prometheus-format metrics such as:

```text
node_cpu_seconds_total
node_memory_MemAvailable_bytes
node_filesystem_size_bytes
node_network_receive_bytes_total
```

Repeat on both monitored EC2 instances.

## 4. Configure AWS Security Groups

Monitoring EC2 security group:

| Port | Source | Purpose |
|---|---|---|
| 9090 | Your public IP | Prometheus UI |
| 3000 | Your public IP | Grafana UI |
| 9093 | Your public IP | Alertmanager UI |

Node 1 and Node 2 security groups:

| Port | Source | Purpose |
|---|---|---|
| 9100 | Monitoring EC2 security group | Node Exporter metrics |

Important:
- Do not expose Node Exporter port 9100 to the entire internet.
- Prefer private IP addresses for Prometheus scrape targets.
- Do not expose monitoring UIs to `0.0.0.0/0`.
- Use SSH tunnels or restricted security group rules for administrative access.

## 5. Install Prometheus on Monitoring EC2

Prometheus installation directory:

```text
/opt/prometheus
```

Binary:

```text
/opt/prometheus/prometheus
```

Configuration:

```text
/opt/prometheus/prometheus.yml
```

### Verify existing installation

```bash
ls -l /opt/prometheus/
```

Check service:

```bash
sudo systemctl status prometheus --no-pager
```

### Prometheus configuration

Edit:

```bash
sudo vi /opt/prometheus/prometheus.yml
```

Example configuration:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "/opt/prometheus/alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - "localhost:9093"

scrape_configs:

  - job_name: "prometheus"
    static_configs:
      - targets:
          - "localhost:9090"

  - job_name: "node-1"
    static_configs:
      - targets:
          - "NODE-1-PRIVATE-IP:9100"

  - job_name: "node-2"
    static_configs:
      - targets:
          - "NODE-2-PRIVATE-IP:9100"
```

Replace the two placeholders with the actual private IP addresses of Node 1 and Node 2.

### Validate configuration

```bash
sudo /opt/prometheus/promtool check config /opt/prometheus/prometheus.yml
```

Expected:

```text
SUCCESS
```

### Restart Prometheus

```bash
sudo systemctl restart prometheus
```

Check:

```bash
sudo systemctl status prometheus --no-pager
```

### Access Prometheus

```text
http://MONITORING-EC2-PUBLIC-IP:9090
```

## 6. Verify Prometheus Targets

Open:

```text
http://MONITORING-EC2-PUBLIC-IP:9090/targets
```

Expected:

| Target | Health |
|---|---|
| prometheus | UP |
| node-1 | UP |
| node-2 | UP |

### Check through API

```bash
curl -s http://localhost:9090/api/v1/targets | python3 -m json.tool
```

### Check through PromQL

Open Prometheus Graph:

```text
http://MONITORING-EC2-PUBLIC-IP:9090/graph
```

Query:

```promql
up
```

Expected:

```text
prometheus = 1
node-1 = 1
node-2 = 1
```

Meaning:

- `1` = Target is reachable.
- `0` = Target scrape failed.

## 7. Prometheus Alert Rules

Create:

```bash
sudo vi /opt/prometheus/alert_rules.yml
```

### Instance Down Alert

```yaml
groups:
- name: InstanceDown
  rules:
  - alert: InstanceDownAlert
    expr: up < 1
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "Instance is Down: {{ $labels.instance }}"
      description: "Prometheus cannot scrape {{ $labels.instance }}"
```

### CPU Utilization Alert

```yaml
- name: CPUUtilisationHigh
  rules:
  - alert: CPUUtilisationHigh
    expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]) * 100)) > 0.01
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "CPU Utilisation is high"
```

Note: `0.01` is a deliberately low threshold for lab testing. For real monitoring, use a suitable threshold such as 80%.

### Validate rules

```bash
sudo /opt/prometheus/promtool check rules /opt/prometheus/alert_rules.yml
```

Validate complete configuration:

```bash
sudo /opt/prometheus/promtool check config /opt/prometheus/prometheus.yml
```

Restart:

```bash
sudo systemctl restart prometheus
```

### Verify alerts

```text
http://MONITORING-EC2-PUBLIC-IP:9090/alerts
```

```text
http://MONITORING-EC2-PUBLIC-IP:9090/rules
```

## 8. Install Grafana

Grafana is installed on the Monitoring EC2 instance.

### Create repository

```bash
sudo tee /etc/yum.repos.d/grafana.repo <<'EOF'
[grafana]
name=grafana
baseurl=https://rpm.grafana.com
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://rpm.grafana.com/gpg.key
EOF
```

### Install

```bash
sudo dnf install grafana -y
```

### Enable and start

```bash
sudo systemctl daemon-reload

sudo systemctl enable grafana-server

sudo systemctl start grafana-server
```

### Verify

```bash
sudo systemctl status grafana-server --no-pager
```

### Access Grafana

```text
http://MONITORING-EC2-PUBLIC-IP:3000
```

Default login:

```text
Username: admin
Password: admin
```

Change the default password when prompted.

## 9. Configure Prometheus as Grafana Data Source

In Grafana:

1. Open Connections.
2. Select Data sources.
3. Click Add data source.
4. Select Prometheus.
5. Enter the Prometheus server URL.

```text
http://localhost:9090
```

6. Click Save & test.

Expected:

```text
Successfully queried the Prometheus API.
```

Important: This localhost URL works because Grafana and Prometheus are installed on the same EC2 host.

## 10. Import Node Exporter Dashboard

In Grafana:

1. Open Dashboards.
2. Select New.
3. Click Import.
4. Enter dashboard ID:

```text
1860
```

5. Click Load.
6. Select the Prometheus data source.
7. Click Import.

The Node Exporter Full dashboard displays:

- CPU utilization
- Memory usage
- Disk utilization
- Filesystem information
- Network traffic
- System uptime

Select each EC2 instance using the Instance dropdown.

## 11. Important PromQL Queries

### Check all targets

```promql
up
```

### Check only EC2 targets

```promql
up{job=~"node-.*"}
```

### CPU utilization percentage

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

### Memory utilization percentage

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

### Available memory

```promql
node_memory_MemAvailable_bytes
```

### Disk utilization percentage

```promql
100 * (1 - node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"})
```

### Network received bytes per second

```promql
rate(node_network_receive_bytes_total[5m])
```

### Network transmitted bytes per second

```promql
rate(node_network_transmit_bytes_total[5m])
```

### System uptime in seconds

```promql
node_time_seconds - node_boot_time_seconds
```

## 12. Alertmanager Integration

Alertmanager installation:

```text
/opt/alertmanager
```

Configuration:

```text
/opt/alertmanager/alertmanager.yml
```

Service:

```bash
sudo systemctl status alertmanager --no-pager
```

Health check:

```bash
curl http://localhost:9093/-/healthy
```

Expected:

```text
Healthy
```

### Verify Prometheus to Alertmanager integration

```bash
curl -s http://localhost:9093/api/v2/alerts
```

Check Alertmanager UI:

```text
http://MONITORING-EC2-PUBLIC-IP:9093
```

Email notifications require valid SMTP credentials. If using Amazon SES, configure SES SMTP credentials separately; they are not the same as Gmail credentials or AWS access keys.

## 13. Troubleshooting Commands

### Prometheus service

```bash
sudo systemctl status prometheus --no-pager
sudo journalctl -u prometheus -n 100 --no-pager
```

### Grafana service

```bash
sudo systemctl status grafana-server --no-pager
sudo journalctl -u grafana-server -n 100 --no-pager
```

### Node Exporter service

```bash
sudo systemctl status node_exporter --no-pager
sudo journalctl -u node_exporter -n 100 --no-pager
```

### Alertmanager service

```bash
sudo systemctl status alertmanager --no-pager
sudo journalctl -u alertmanager -n 100 --no-pager
```

### Check listening ports

```bash
sudo ss -lntp
```

### Check Node Exporter locally

```bash
curl -I http://localhost:9100/metrics
```

### Check Node Exporter remotely from Monitoring EC2

```bash
curl -I http://NODE-PRIVATE-IP:9100/metrics
```

### Common errors

| Error | Possible cause |
|---|---|
| Connection refused | Node Exporter stopped or not listening on the expected address/port |
| Connection timed out | Security group, network ACL or routing issue |
| Target DOWN | Prometheus cannot scrape target |
| Grafana no data | Incorrect data source or PromQL query |
| Dashboard empty | Target is down or required metrics are missing |
| Email not received | SMTP credentials, SES sandbox, recipient verification or notification routing |

## 14. Test Instance Down Alert

On one monitored EC2 instance:

```bash
sudo systemctl stop node_exporter
```

Wait for Prometheus to detect the failure.

Check:

```promql
up{job="node-1"}
```

Expected:

```text
0
```

Check:

```text
http://MONITORING-EC2-PUBLIC-IP:9090/alerts
```

The InstanceDownAlert should become firing after its configured `for: 1m` period.

Restore Node Exporter:

```bash
sudo systemctl start node_exporter
```

Verify:

```promql
up{job="node-1"}
```

Expected:

```text
1
```

## 15. Useful URLs

| Tool | URL |
|---|---|
| Prometheus | `http://MONITORING-IP:9090` |
| Prometheus Targets | `http://MONITORING-IP:9090/targets` |
| Prometheus Alerts | `http://MONITORING-IP:9090/alerts` |
| Prometheus Rules | `http://MONITORING-IP:9090/rules` |
| Grafana | `http://MONITORING-IP:3000` |
| Alertmanager | `http://MONITORING-IP:9093` |

## 16. Important Linux Paths

| Component | Path |
|---|---|
| Prometheus binary | `/opt/prometheus/prometheus` |
| Prometheus config | `/opt/prometheus/prometheus.yml` |
| Prometheus rules | `/opt/prometheus/alert_rules.yml` |
| Prometheus tool | `/opt/prometheus/promtool` |
| Alertmanager binary | `/opt/alertmanager/alertmanager` |
| Alertmanager config | `/opt/alertmanager/alertmanager.yml` |
| Alertmanager tool | `/opt/alertmanager/amtool` |
| Node Exporter binary | `/usr/local/bin/node_exporter` |
| Node Exporter service | `/etc/systemd/system/node_exporter.service` |
| Grafana repository | `/etc/yum.repos.d/grafana.repo` |

## 17. Interview Questions

1. What is Prometheus?
2. What is Node Exporter?
3. What is the difference between Prometheus and Grafana?
4. How does Prometheus collect metrics from EC2?
5. What is a scrape interval?
6. What is a Prometheus target?
7. What is PromQL?
8. What does the `up` metric indicate?
9. What happens when a monitored EC2 instance goes down?
10. What is Alertmanager?
11. How do you configure Prometheus as a Grafana data source?
12. How do you create CPU and memory dashboards?
13. How do you troubleshoot a DOWN target?
14. How do you secure Prometheus and Node Exporter ports?
15. How would you monitor 100 EC2 instances?

## 18. Final Project Checklist

- [ ] Node Exporter installed on Node 1.
- [ ] Node Exporter installed on Node 2.
- [ ] Node Exporter services enabled.
- [ ] Security groups configured securely.
- [ ] Prometheus installed on Monitoring EC2.
- [ ] Prometheus scrape configuration completed.
- [ ] Both Node Exporter targets showing UP.
- [ ] Alert rules configured and validated.
- [ ] Alertmanager integrated.
- [ ] Grafana installed.
- [ ] Prometheus data source connected.
- [ ] Node Exporter Full dashboard imported.
- [ ] CPU, memory, disk and network metrics visible.
- [ ] Instance Down alert tested.
- [ ] Email notifications tested separately.

**Project outcome:** Centralized EC2 monitoring using Prometheus, Node Exporter, Grafana and Alertmanager on AWS.
```
