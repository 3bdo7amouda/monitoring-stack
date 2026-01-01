# Automated Monitoring Stack with Prometheus, Grafana & Alertmanager

A fully automated, production-ready monitoring solution using Prometheus, Alertmanager, Grafana, and Node Exporter. Deployed with Ansible on rootless Podman containers across multiple servers.

## 📋 Table of Contents

- [Architecture](#-architecture)
- [Quick Start](#-quick-start)
- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Service Access](#-service-access)
- [Monitoring & Alerting](#-monitoring--alerting)
- [Customization](#-customization)
- [Troubleshooting](#-troubleshooting)
- [Maintenance](#-maintenance)
- [Project Structure](#-project-structure)

## 🏗️ Architecture

This monitoring stack is deployed across three servers:

```
┌─────────────────────────────────────────────────────────────────┐
│ MONITORING SERVER (10.0.7.190)                                  │
├─────────────────────────────────────────────────────────────────┤
│ • Prometheus:9090      - Metrics storage & querying             │
│ • Alertmanager:9093    - Alert routing & notifications          │
│ • Grafana:3000         - Dashboards & visualization             │
│ • Node Exporter:9100   - System metrics                         │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ NGINX SERVER (10.0.141.247)                                     │
├─────────────────────────────────────────────────────────────────┤
│ • Nginx:8080           - Web server                             │
│ • Node Exporter:9100   - System metrics                         │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ APACHE SERVER (10.0.131.208)                                    │
├─────────────────────────────────────────────────────────────────┤
│ • Apache:8081          - Web server                             │
│ • Node Exporter:9100   - System metrics                         │
└─────────────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### Step 1: Configure Email Alerts

Edit the configuration file:
```bash
vi ~/monitoring-stack/inventories/group_vars/all.yml
```

Update these settings:
```yaml
alert_email_to: "your-email@gmail.com"
alert_email_auth_username: "your-email@gmail.com"
alert_email_auth_password: "your-16-digit-app-password"
```

**Get Gmail App Password:**
1. Go to: https://myaccount.google.com/security
2. Enable "2-Step Verification"
3. Click "App passwords"
4. Select "Mail" and "Other (Custom name)"
5. Copy the 16-digit password and paste it in the config

### Step 2: Install Ansible Collections

Install required Ansible collections:
```bash
cd ~/monitoring-stack
ansible-galaxy collection install -r collections/requirements.yml
```

### Step 3: Deploy

Deploy Node Exporter to all servers:
```bash
ansible-playbook playbooks/deploy-node-exporter.yml
```

Deploy the monitoring stack:
```bash
ansible-playbook playbooks/deploy-monitoring-stack.yml
```

### Step 4: Verify

Check service status:
```bash
systemctl --user status prometheus alertmanager grafana node_exporter
```

Access the web interfaces to confirm everything is working.

## ✨ Features

- **Fully Automated Deployment** - Ansible-based infrastructure as code
- **Rootless Containers** - All services run as non-root using Podman
- **Systemd Integration** - Services auto-start on boot
- **Pre-configured Dashboards** - Node Exporter Full dashboard included
- **Email Alerts** - Automated alerting via Alertmanager
- **Multi-Server Monitoring** - Monitor multiple hosts from a central location
- **Customizable Thresholds** - All alert values configurable
- **Production Ready** - Security best practices implemented

## 📦 Prerequisites

- **Operating System**: RHEL-based Linux (RHEL, CentOS, Rocky Linux)
- **Ansible**: Version 2.9 or higher
- **Ansible Collections**: 
  - `community.general`
  - `containers.podman`
- **Podman**: Rootless podman installed and configured
- **SSH Access**: SSH key-based authentication to all servers
- **User Permissions**: User lingering enabled for systemd services

## 📥 Installation

### 1. Clone or Copy the Project

```bash
cd ~
# Project should be in ~/monitoring-stack
```

### 2. Configure Inventory

Edit `inventories/hosts.yml` with your server IPs:
```yaml
monitoring:
  hosts:
    monitoring-server:
      ansible_host: 10.0.7.190
      ansible_connection: local

webservers:
  hosts:
    nginx-server:
      ansible_host: 10.0.141.247
    apache-server:
      ansible_host: 10.0.131.208
```

### 3. Configure Variables

Edit `group_vars/all.yml` with your settings (see [Configuration](#-configuration))

### 4. Run Preparation Script

```bash
chmod +x prepare.sh
./prepare.sh
```

This will:
- Install required Ansible collections
- Pre-pull all container images
- Verify connectivity to all hosts

## ⚙️ Configuration

All configuration is centralized in `group_vars/all.yml`:

### Server Configuration
```yaml
monitoring_server_ip: "10.0.7.190"
nginx_server_ip: "10.0.141.247"
apache_server_ip: "10.0.131.208"
```

### Service Ports
```yaml
node_exporter_port: 9100
prometheus_port: 9090
alertmanager_port: 9093
grafana_port: 3000
nginx_port: 8080
apache_port: 8081
```

### Container Versions
```yaml
node_exporter_version: "1.7.0"
prometheus_version: "2.48.0"
alertmanager_version: "0.26.0"
grafana_version: "10.2.3"
nginx_version: "1.25"
apache_version: "2.4"
```

### Prometheus Settings
```yaml
prometheus_retention_days: "15d"
prometheus_scrape_interval: "15s"
prometheus_evaluation_interval: "15s"
```

### Grafana Settings
```yaml
grafana_admin_user: "admin"
grafana_admin_password: "admin"
grafana_allow_signup: false
grafana_analytics_enabled: false
```

### Email Configuration
```yaml
alert_email_to: "admin@example.com"
alert_email_from: "alertmanager@monitoring.local"
alert_email_smarthost: "smtp.gmail.com:587"
alert_email_auth_username: "your-email@gmail.com"
alert_email_auth_password: "your-app-password"
```

### Alert Thresholds
```yaml
alert_cpu_threshold: 80
alert_memory_threshold: 80
alert_disk_threshold: 80
alert_node_down_duration: "1m"
```

## 🎯 Service Access

| Service | URL | Default Credentials |
|---------|-----|---------------------|
| **Grafana** | http://10.0.7.190:3000 | admin / admin |
| **Prometheus** | http://10.0.7.190:9090 | None |
| **Alertmanager** | http://10.0.7.190:9093 | None |
| **Nginx** | http://10.0.141.247:8080 | None |
| **Apache** | http://10.0.131.208:8081 | None |

**Important:** Change the Grafana admin password after first login!

## 📊 Monitoring & Alerting

### Pre-configured Dashboards

**Node Exporter Full Dashboard** includes:
- CPU Usage (gauge + time series)
- Memory Usage (gauge + time series)
- Disk Usage (gauge)
- System Load Average
- Network Traffic (RX/TX)
- Disk I/O Operations
- Auto-refresh every 30 seconds

### Alert Rules

Pre-configured alerts with email notifications:

| Alert | Condition | Duration |
|-------|-----------|----------|
| **NodeDown** | Node Exporter unreachable | 1 minute |
| **HighCPUUsage** | CPU > 80% | 5 minutes |
| **HighMemoryUsage** | Memory > 80% | 5 minutes |
| **HighDiskUsage** | Disk > 80% | 5 minutes |
| **HighLoadAverage** | Load > 80% of cores | 10 minutes |
| **PrometheusDown** | Prometheus unreachable | 1 minute |
| **AlertmanagerDown** | Alertmanager unreachable | 1 minute |
| **WebServerDown** | Web server unreachable | 1 minute |

All thresholds are customizable in `group_vars/all.yml`.

## 🔧 Customization

### Change Alert Thresholds

Edit `group_vars/all.yml`:
```yaml
alert_cpu_threshold: 90        # Change from 80 to 90
alert_memory_threshold: 85     # Change from 80 to 85
alert_disk_threshold: 75       # Change from 80 to 75
alert_node_down_duration: "2m" # Change from 1m to 2m
```

Then redeploy:
```bash
ansible-playbook playbooks/deploy-monitoring-stack.yml
```

### Change Container Versions

Edit `group_vars/all.yml`:
```yaml
prometheus_version: "2.49.0"  # Update to newer version
grafana_version: "10.3.0"     # Update to newer version
```

Pull new images and redeploy:
```bash
./prepare.sh
ansible-playbook playbooks/deploy-monitoring-stack.yml
```

### Change Data Retention

Edit `group_vars/all.yml`:
```yaml
prometheus_retention_days: "30d"  # Change from 15d to 30d
```

Redeploy Prometheus:
```bash
ansible-playbook playbooks/deploy-monitoring-stack.yml --tags prometheus
```

### Change Scrape Intervals

Edit `group_vars/all.yml`:
```yaml
prometheus_scrape_interval: "30s"     # Change from 15s
prometheus_evaluation_interval: "30s" # Change from 15s
```

Redeploy Prometheus:
```bash
ansible-playbook playbooks/deploy-monitoring-stack.yml --tags prometheus
```

### Use Different SMTP Provider

For providers other than Gmail, update in `group_vars/all.yml`:
```yaml
alert_email_smarthost: "smtp.yourprovider.com:587"
alert_email_auth_username: "your-username"
alert_email_auth_password: "your-password"
```

## 🔍 Troubleshooting

### Check Service Status

```bash
# On monitoring server
systemctl --user status prometheus
systemctl --user status alertmanager
systemctl --user status grafana
systemctl --user status node_exporter

# On web servers (via SSH)
ssh nginx-server "systemctl --user status node_exporter"
```

### View Service Logs

```bash
# Real-time logs
journalctl --user -u prometheus -f
journalctl --user -u alertmanager -f
journalctl --user -u grafana -f
journalctl --user -u node_exporter -f

# Last 100 lines
journalctl --user -u prometheus -n 100
```

### Restart Services

```bash
# Restart individual service
systemctl --user restart prometheus
systemctl --user restart alertmanager
systemctl --user restart grafana

# Restart all monitoring services
systemctl --user restart prometheus alertmanager grafana node_exporter
```

### Check Container Status

```bash
# List running containers
podman ps

# View container logs
podman logs prometheus
podman logs alertmanager
podman logs grafana

# Inspect container
podman inspect prometheus
```

### Common Issues

**Services not starting:**
- Check user lingering: `loginctl show-user $USER | grep Linger`
- Enable if needed: `sudo loginctl enable-linger $USER`

**Permission denied errors:**
- Verify XDG_RUNTIME_DIR: `echo $XDG_RUNTIME_DIR`
- Should be: `/run/user/$(id -u)`

**Email alerts not working:**
- Verify SMTP settings in Alertmanager UI
- Check Alertmanager logs: `journalctl --user -u alertmanager -f`
- Test email with Gmail App Password (not regular password)

**Grafana dashboard not loading:**
- Check if datasource is configured: Grafana → Configuration → Data Sources
- Verify Prometheus is reachable: `curl http://localhost:9090/-/healthy`

**Variable not found errors:**
- Ensure all variables are defined in `group_vars/all.yml`
- Variables are inherited by all roles
- Check syntax: `ansible-playbook --syntax-check playbooks/deploy-monitoring-stack.yml`

## 🛠️ Maintenance

### Update Container Images

Pull latest images and redeploy:
```bash
./prepare.sh
ansible-playbook playbooks/deploy-monitoring-stack.yml
```

### Backup Data

```bash
# Backup Prometheus data
tar -czf prometheus-backup-$(date +%Y%m%d).tar.gz ~/prometheus-data

# Backup Grafana data
tar -czf grafana-backup-$(date +%Y%m%d).tar.gz ~/grafana-data

# Backup Alertmanager data
tar -czf alertmanager-backup-$(date +%Y%m%d).tar.gz ~/alertmanager-data

# Backup all configurations
tar -czf monitoring-config-$(date +%Y%m%d).tar.gz ~/monitoring-stack
```

### Restore from Backup

```bash
# Stop services
systemctl --user stop prometheus alertmanager grafana

# Restore data
tar -xzf prometheus-backup-YYYYMMDD.tar.gz -C ~/

# Start services
systemctl --user start prometheus alertmanager grafana
```

### Clean Up Old Data

```bash
# Prometheus auto-manages retention based on prometheus_retention_days
# To manually clean old data:
systemctl --user stop prometheus
rm -rf ~/prometheus-data/chunks_head/*
systemctl --user start prometheus
```

## 📁 Project Structure

```
monitoring-stack/
├── prepare.sh                     # Environment preparation script
├── ansible.cfg                    # Ansible configuration
├── README.md                      # This file
│
├── group_vars/
│   └── all.yml                    # Global variables (CUSTOMIZE THIS)
│
├── inventories/
│   └── hosts.yml                  # Server inventory
│
├── playbooks/
│   ├── deploy-node-exporter.yml   # Node Exporter deployment
│   └── deploy-monitoring-stack.yml # Monitoring stack deployment
│
└── roles/
    ├── node_exporter/             # Node Exporter role
    ├── prometheus/                # Prometheus role
    ├── alertmanager/              # Alertmanager role
    ├── grafana/                   # Grafana role
    ├── nginx/                     # Nginx role
    └── apache/                    # Apache role
```

## 🔐 Security Notes

- **Rootless Containers**: All services run as non-root users for enhanced security
- **Grafana Password**: Change default password immediately after first login
- **SMTP Credentials**: Use App Passwords, not your main account password
- **Ansible Vault**: Consider using Ansible Vault for sensitive data in production
- **Firewall**: Ensure proper firewall rules are configured for service ports
- **SSH Keys**: Use SSH key-based authentication, not passwords

## 📝 Best Practices

1. **Change default passwords** immediately after deployment
2. **Enable HTTPS** for Grafana in production (configure reverse proxy)
3. **Regular backups** of Prometheus, Grafana, and Alertmanager data
4. **Monitor disk usage** on the monitoring server
5. **Test alerts** after initial deployment
6. **Review and adjust** alert thresholds based on your environment
7. **Keep images updated** regularly for security patches
8. **Use Ansible Vault** for production secrets

## 🆘 Getting Help

1. Check the [Troubleshooting](#-troubleshooting) section
2. Review service logs using `journalctl`
3. Check service status with `systemctl --user status <service>`
4. Verify configuration in `group_vars/all.yml`
5. Check Ansible playbook syntax before deploying

## 📄 License

This project is provided as-is for educational and production use.

## 🙏 Acknowledgments

Built with:
- [Prometheus](https://prometheus.io/) - Metrics collection and storage
- [Grafana](https://grafana.com/) - Visualization and dashboards
- [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) - Alert routing
- [Node Exporter](https://github.com/prometheus/node_exporter) - System metrics
- [Ansible](https://www.ansible.com/) - Automation and orchestration
- [Podman](https://podman.io/) - Rootless container runtime

---

**Deployed with ❤️ using Ansible and Podman**
