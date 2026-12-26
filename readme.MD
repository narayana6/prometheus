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
```




=========================================
# Prometheus & Grafana on AWS EC2
## Complete Installation, Configuration, Monitoring & Troubleshooting Guide

**Project:** Centralized EC2 Monitoring  
**Cloud:** AWS  
**Region:** us-east-1  
**OS:** Amazon Linux 2023  
**Monitoring stack:** Prometheus + Node Exporter + Grafana + Alertmanager

---

# 1. Project Architecture

## Objective

Build centralized monitoring for multiple AWS EC2 Linux instances using Prometheus and Grafana.

The monitoring server collects metrics from monitored EC2 instances, evaluates alerting rules, and displays system health through Grafana dashboards.

```text
                  AWS CLOUD
              Region: us-east-1

       +----------------+  +----------------+
       |   EC2 Node 1   |  |   EC2 Node 2   |
       |                |  |                |
       | Node Exporter  |  | Node Exporter  |
       | Port: 9100     |  | Port: 9100     |
       +-------+--------+  +-------+--------+
               |                   |
               +---------+---------+
                         |
                         v
             +------------------------+
             |    Monitoring EC2      |
             |                        |
             |     Prometheus        |
             |       :9090           |
             |          |             |
             |    Alertmanager       |
             |       :9093           |
             |                        |
             |       Grafana         |
             |       :3000           |
             +------------------------+
                         |
                         v
                Monitoring Dashboard
                  and Notifications
```

## Component responsibilities

| Component | Responsibility |
|---|---|
| Prometheus | Metrics collection and time-series storage |
| Node Exporter | Linux system metrics |
| Grafana | Dashboards and visualization |
| Alertmanager | Alert grouping, routing and notifications |
| Amazon SES | Optional AWS email notification service |

---

# 2. EC2 Infrastructure Details

| Server | Role | Port |
|---|---|---|
| Monitoring EC2 | Prometheus, Grafana, Alertmanager | 9090, 3000, 9093 |
| Node 1 | Node Exporter | 9100 |
| Node 2 | Node Exporter | 9100 |

### Monitoring EC2

```text
Public IP: 3.238.38.61
Private IP: 172.31.14.176
Instance type: t3.small
```

Use private IP addresses for Node Exporter scrape targets whenever possible.

---

# 3. Installation Directory Structure

## Prometheus

Installation directory:

```text
/opt/prometheus/
```

```text
/opt/prometheus/
├── prometheus
├── promtool
├── prometheus.yml
├── alert_rules.yml
├── consoles/
└── console_libraries/
```

## Alertmanager

Installation directory:

```text
/opt/alertmanager/
```

```text
/opt/alertmanager/
├── alertmanager
├── amtool
└── alertmanager.yml
```

## Node Exporter

```text
/opt/node_exporter
```

Systemd service:

```text
/etc/systemd/system/node_exporter.service
```

## Grafana

Grafana is installed through the RPM repository.

Important paths:

```text
/etc/grafana/
/var/lib/grafana/
/var/log/grafana/
/etc/yum.repos.d/grafana.repo
```

## Inspect all installation directories

```bash
ls -lah /opt/

ls -lah /opt/prometheus/

ls -lah /opt/alertmanager/

ls -lah /etc/grafana/
```

---

# 4. Node Exporter Installation

Perform these steps on Node 1 and Node 2.

## Step 1: Create service user

```bash
sudo useradd --no-create-home --shell /sbin/nologin node_exporter
```

## Step 2: Download Node Exporter

```bash
cd /tmp

wget https://github.com/prometheus/node_exporter/releases/download/v1.10.2/node_exporter-1.10.2.linux-amd64.tar.gz
```

## Step 3: Extract package

```bash
tar -xvf node_exporter-1.10.2.linux-amd64.tar.gz
```

## Step 4: Copy binary

```bash
sudo cp node_exporter-1.10.2.linux-amd64/node_exporter /usr/local/bin/

sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

## Step 5: Create systemd service

```bash
sudo vi /etc/systemd/system/node_exporter.service
```

Configuration:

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

## Step 6: Start service

```bash
sudo systemctl daemon-reload

sudo systemctl enable --now node_exporter
```

## Step 7: Verify service

```bash
sudo systemctl status node_exporter --no-pager
```

## Step 8: Verify metrics

```bash
curl http://localhost:9100/metrics
```

Expected metric examples:

```text
node_cpu_seconds_total
node_memory_MemAvailable_bytes
node_memory_MemTotal_bytes
node_filesystem_size_bytes
node_network_receive_bytes_total
```

---

# 5. AWS Security Group Configuration

Security groups must allow communication between the monitoring server and monitored instances.

## Monitoring EC2 security group

| Port | Source | Purpose |
|---|---|---|
| 22 | Admin IP | SSH |
| 9090 | Admin IP | Prometheus UI |
| 3000 | Admin IP | Grafana UI |
| 9093 | Admin IP | Alertmanager UI |

## Node 1 and Node 2 security groups

| Port | Source | Purpose |
|---|---|---|
| 22 | Admin IP | SSH |
| 9100 | Monitoring EC2 security group | Node Exporter |

**Security best practice:**

Never expose ports 9100, 9090, 3000 or 9093 to the entire internet. Restrict access to trusted sources.

---

# 6. Prometheus Installation and Configuration

Installation directory:

```text
/opt/prometheus/
```

## Step 1: Verify Prometheus installation

```bash
ls -l /opt/prometheus/
```

## Step 2: Check systemd service

```bash
sudo systemctl cat prometheus
```

Expected service command:

```ini
ExecStart=/opt/prometheus/prometheus --config.file=/opt/prometheus/prometheus.yml
```

## Step 3: Configure Prometheus

File:

```text
/opt/prometheus/prometheus.yml
```

Edit:

```bash
sudo vi /opt/prometheus/prometheus.yml
```

Configuration:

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

Replace placeholders with the actual private IP addresses.

## Step 4: Understand configuration parameters

| Parameter | Description |
|---|---|
| global | Global Prometheus settings |
| scrape_interval | How frequently metrics are collected |
| evaluation_interval | How frequently alert rules are evaluated |
| rule_files | External alert rule files |
| alerting | Alertmanager integration |
| scrape_configs | Target monitoring configuration |
| job_name | Monitoring job identification |
| targets | IP address and port of monitored systems |

## Step 5: Validate configuration

```bash
sudo /opt/prometheus/promtool check config /opt/prometheus/prometheus.yml
```

Expected:

```text
SUCCESS
```

## Step 6: Restart Prometheus

```bash
sudo systemctl restart prometheus
```

## Step 7: Verify service

```bash
sudo systemctl status prometheus --no-pager
```

---

# 7. Prometheus Targets Verification

Open:

```text
http://MONITORING-PUBLIC-IP:9090/targets
```

Expected:

| Job | Health |
|---|---|
| prometheus | UP |
| node-1 | UP |
| node-2 | UP |

## Check target status through API

```bash
curl -s http://localhost:9090/api/v1/targets | python3 -m json.tool
```

## Check using PromQL

```promql
up
```

Interpretation:

```text
1 = Target is UP
0 = Target is DOWN
```

Check only EC2 instances:

```promql
up{job=~"node-.*"}
```

Check failed targets:

```promql
up{job=~"node-.*"} == 0
```

---

# 8. Prometheus Alert Rules

File:

```text
/opt/prometheus/alert_rules.yml
```

Create:

```bash
sudo vi /opt/prometheus/alert_rules.yml
```

## Alert 1: Instance Down

```yaml
groups:
- name: InstanceDown
  rules:
  - alert: InstanceDownAlert
    expr: up{job=~"node-.*"} == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "Instance is Down: {{ $labels.instance }}"
      description: "Prometheus cannot scrape {{ $labels.instance }}"
```

## Alert 2: High CPU Utilization

```yaml
- name: CPUUtilisationHigh
  rules:
  - alert: CPUUtilisationHigh
    expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "CPU utilization is high"
      description: "CPU utilization is above 80% on {{ $labels.instance }}"
```

For testing, use a deliberately low CPU threshold such as `0.01`, then restore a production threshold.

## Validate alert rules

```bash
sudo /opt/prometheus/promtool check rules /opt/prometheus/alert_rules.yml
```

## Validate complete configuration

```bash
sudo /opt/prometheus/promtool check config /opt/prometheus/prometheus.yml
```

## Restart Prometheus

```bash
sudo systemctl restart prometheus
```

## Check rules

```text
http://MONITORING-PUBLIC-IP:9090/rules
```

## Check alerts

```text
http://MONITORING-PUBLIC-IP:9090/alerts
```

---

# 9. Alertmanager Installation and Configuration

Installation directory:

```text
/opt/alertmanager/
```

## Check service

```bash
sudo systemctl status alertmanager --no-pager
```

## Configuration file

```text
/opt/alertmanager/alertmanager.yml
```

Edit:

```bash
sudo vi /opt/alertmanager/alertmanager.yml
```

Example basic routing configuration:

```yaml
global:
  resolve_timeout: 5m

route:
  receiver: default-receiver
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 1m
  repeat_interval: 1h

receivers:
  - name: default-receiver
```

## Validate Alertmanager configuration

```bash
sudo /opt/alertmanager/amtool check-config /opt/alertmanager/alertmanager.yml
```

## Restart Alertmanager

```bash
sudo systemctl restart alertmanager
```

## Verify health

```bash
curl http://localhost:9093/-/healthy
```

Expected:

```text
Healthy
```

## View alerts

```bash
curl -s http://localhost:9093/api/v2/alerts | python3 -m json.tool
```

UI:

```text
http://MONITORING-PUBLIC-IP:9093
```

---

# 10. Amazon SES Email Integration (Optional)

Amazon SES can be used instead of Gmail SMTP.

General procedure:

1. Open Amazon SES in AWS.
2. Select `us-east-1`.
3. Verify sender identity.
4. Check whether SES account is in Sandbox or Production.
5. Verify recipients if still in Sandbox.
6. Create SES SMTP credentials.
7. Configure Alertmanager SMTP settings.
8. Validate configuration.
9. Restart Alertmanager.
10. Test a fresh alert notification.

SMTP endpoint:

```text
email-smtp.us-east-1.amazonaws.com
```

SMTP port:

```text
587
```

Example configuration:

```yaml
global:
  resolve_timeout: 5m
  smtp_smarthost: 'email-smtp.us-east-1.amazonaws.com:587'
  smtp_from: 'verified-sender@example.com'
  smtp_auth_username: 'SES_SMTP_USERNAME'
  smtp_auth_password: 'SES_SMTP_PASSWORD'
  smtp_require_tls: true

route:
  receiver: email-alerts
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 1m
  repeat_interval: 1h

receivers:
  - name: email-alerts
    email_configs:
      - to: 'verified-recipient@example.com'
        send_resolved: true
```

Important:

- SES SMTP credentials are not Gmail passwords.
- SES SMTP credentials are not ordinary AWS access keys.
- Keep credentials out of GitHub.
- Sandbox accounts can only send to verified recipients.
- Request production access when required.

---

# 11. Grafana Installation

Grafana runs on the monitoring EC2.

## Step 1: Create Grafana repository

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

## Step 2: Install

```bash
sudo dnf install grafana -y
```

## Step 3: Enable service

```bash
sudo systemctl daemon-reload

sudo systemctl enable grafana-server

sudo systemctl start grafana-server
```

## Step 4: Verify

```bash
sudo systemctl status grafana-server --no-pager
```

## Step 5: Access UI

```text
http://MONITORING-PUBLIC-IP:3000
```

Default credentials:

```text
Username: admin
Password: admin
```

Change the password after the first login.

---

# 12. Configure Prometheus Data Source in Grafana

Steps:

1. Login to Grafana.
2. Navigate to Connections.
3. Open Data sources.
4. Click Add data source.
5. Select Prometheus.
6. Enter server URL:

```text
http://localhost:9090
```

7. Click Save & test.

Expected result:

```text
Successfully queried the Prometheus API.
```

---

# 13. Import Grafana Dashboard

Dashboard ID:

```text
1860
```

Steps:

1. Open Grafana.
2. Navigate to Dashboards.
3. Click New → Import.
4. Enter `1860`.
5. Click Load.
6. Select Prometheus data source.
7. Click Import.

Dashboard panels include:

- CPU utilization
- Memory utilization
- Disk usage
- Network throughput
- Filesystem information
- System uptime

Select Node 1 and Node 2 using the dashboard Instance dropdown.

---

# 14. Important PromQL Queries

## Target availability

```promql
up
```

## CPU utilization

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

## Memory utilization

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

## Available memory

```promql
node_memory_MemAvailable_bytes
```

## Disk utilization

```promql
100 * (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes)
```

## Network receive rate

```promql
rate(node_network_receive_bytes_total[5m])
```

## Network transmit rate

```promql
rate(node_network_transmit_bytes_total[5m])
```

## System uptime

```promql
node_time_seconds - node_boot_time_seconds
```

---

# 15. Troubleshooting Guide

## Problem 1: Prometheus target DOWN

Check:

```bash
curl -I http://NODE-PRIVATE-IP:9100/metrics
```

On the monitored EC2:

```bash
sudo systemctl status node_exporter --no-pager
```

Check listening port:

```bash
sudo ss -lntp | grep 9100
```

Possible causes:

- Node Exporter stopped.
- Incorrect target IP.
- Security group missing TCP 9100 ingress.
- Incorrect network route.
- Exporter listening on a different address.

## Problem 2: Connection refused

Example:

```text
dial tcp: connect: connection refused
```

Meaning: The destination rejected the connection because no service was accepting it on the requested port, or a firewall actively rejected it.

Check Node Exporter:

```bash
sudo systemctl restart node_exporter
```

Verify:

```bash
curl http://localhost:9100/metrics
```

## Problem 3: Connection timed out

Check:

- Security group.
- Network ACL.
- VPC routing.
- Correct private IP.
- Network connectivity.

## Problem 4: Grafana shows No Data

Check Prometheus:

```bash
curl http://localhost:9090/api/v1/targets
```

Check data source URL:

```text
http://localhost:9090
```

Test query:

```promql
up
```

## Problem 5: Alertmanager email not received

Check:

```bash
curl -s http://localhost:9093/metrics | grep alertmanager_notifications
```

Check:

- SMTP username and password.
- SMTP server and port.
- SES Sandbox or Production status.
- Sender identity verification.
- Recipient verification.
- Alert grouping and repeat interval.
- Alertmanager logs.

---

# 16. Important Systemd Commands

## Prometheus

```bash
sudo systemctl start prometheus
sudo systemctl stop prometheus
sudo systemctl restart prometheus
sudo systemctl status prometheus
sudo systemctl enable prometheus
sudo journalctl -u prometheus -n 100 --no-pager
```

## Alertmanager

```bash
sudo systemctl start alertmanager
sudo systemctl stop alertmanager
sudo systemctl restart alertmanager
sudo systemctl status alertmanager
sudo systemctl enable alertmanager
sudo journalctl -u alertmanager -n 100 --no-pager
```

## Grafana

```bash
sudo systemctl start grafana-server
sudo systemctl stop grafana-server
sudo systemctl restart grafana-server
sudo systemctl status grafana-server
sudo systemctl enable grafana-server
sudo journalctl -u grafana-server -n 100 --no-pager
```

## Node Exporter

```bash
sudo systemctl start node_exporter
sudo systemctl stop node_exporter
sudo systemctl restart node_exporter
sudo systemctl status node_exporter
sudo systemctl enable node_exporter
sudo journalctl -u node_exporter -n 100 --no-pager
```

---

# 17. Configuration Validation Commands

| Component | Validation |
|---|---|
| Prometheus | `/opt/prometheus/promtool check config /opt/prometheus/prometheus.yml` |
| Alert rules | `/opt/prometheus/promtool check rules /opt/prometheus/alert_rules.yml` |
| Alertmanager | `/opt/alertmanager/amtool check-config /opt/alertmanager/alertmanager.yml` |

Always validate configurations before restarting services.

---

# 18. Operational Monitoring Checklist

Daily checks:

```bash
sudo systemctl status prometheus --no-pager

sudo systemctl status alertmanager --no-pager

sudo systemctl status grafana-server --no-pager

curl -s http://localhost:9090/api/v1/targets

curl -s http://localhost:9093/-/healthy
```

Check metrics:

```promql
up
```

Check CPU:

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Check memory:

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

---

# 19. Production Best Practices

1. Use private IPs for internal monitoring.
2. Restrict security group access.
3. Enable persistent storage for Prometheus data.
4. Configure Prometheus retention according to storage capacity.
5. Monitor disk space on the monitoring EC2.
6. Back up Prometheus and Alertmanager configuration files.
7. Store SMTP credentials securely.
8. Use appropriate alert thresholds.
9. Avoid unnecessary high-cardinality labels.
10. Monitor Prometheus and Grafana service health.
11. Configure appropriate EC2 instance sizes as monitoring load grows.
12. Use HTTPS and authentication for production access.
13. Plan high availability for critical monitoring systems.

---

# 20. Interview Questions and Answers

**Q1. What is Prometheus?**

Prometheus is an open-source monitoring and alerting system that collects and stores time-series metrics.

**Q2. What is Node Exporter?**

Node Exporter exposes Linux hardware and operating system metrics for Prometheus.

**Q3. What is Grafana?**

Grafana is a visualization platform used to build dashboards using metrics from data sources such as Prometheus.

**Q4. What is Alertmanager?**

Alertmanager handles alerts generated by Prometheus and supports grouping, routing, silencing and notification delivery.

**Q5. What is a scrape interval?**

It defines how frequently Prometheus collects metrics from a target.

**Q6. What is PromQL?**

Prometheus Query Language is used to query and analyze time-series metrics.

**Q7. What does the `up` metric indicate?**

`up = 1` means the last scrape succeeded. `up = 0` means the scrape failed.

**Q8. What happens when an EC2 instance becomes unavailable?**

Prometheus scrape fails, `up` becomes zero, and the configured alert rule can trigger an InstanceDownAlert.

**Q9. How do you troubleshoot a DOWN target?**

Check the target IP, Node Exporter service, port 9100, security group, VPC routing and Prometheus scrape configuration.

**Q10. How do you monitor multiple EC2 instances?**

Install Node Exporter on each instance and configure each endpoint under Prometheus `scrape_configs`.

---

# 21. Final Project Completion Checklist

- [ ] Two EC2 instances created.
- [ ] Node Exporter installed on both instances.
- [ ] Node Exporter services enabled.
- [ ] Security groups configured.
- [ ] Prometheus installed under `/opt/prometheus`.
- [ ] Prometheus targets configured.
- [ ] Both Node Exporter targets UP.
- [ ] Alert rules configured.
- [ ] Prometheus connected to Alertmanager.
- [ ] Alertmanager installed under `/opt/alertmanager`.
- [ ] Grafana installed and running.
- [ ] Prometheus data source connected.
- [ ] Node Exporter dashboard imported.
- [ ] CPU, memory, disk and network metrics visible.
- [ ] Instance-down alert tested.
- [ ] Email notification configured and tested separately.

---

# 22. Project Summary for Resume / Interview

Implemented centralized AWS EC2 monitoring using Prometheus, Node Exporter, Grafana and Alertmanager. Configured Linux infrastructure metrics collection, Prometheus scrape targets, PromQL queries, CPU and instance availability alert rules, Grafana dashboards, and Alertmanager notification routing. Troubleshot monitoring connectivity, service availability, security group rules and alert delivery.

**End of Documentation**
