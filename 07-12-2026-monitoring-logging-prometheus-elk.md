# DevOps Troubleshooting: Using Monitoring and Logging

**Date:** December 7, 2026  
**Status:** ✅ Completed  

## Overview
This lab covers full-stack observability using **Node Exporter**, **Prometheus**, and **Grafana** for infrastructure/CI/CD metrics and alerting, alongside the **ELK Stack** (**Elasticsearch**, **Logstash**, **Kibana**) and **Jenkins** pipelines for automated log ingestion and metric scraping.

---

## Objectives & Commands

### Objective 1: Monitor Workloads with Prometheus and Grafana
Verified Node Exporter (`http://localhost:9100/metrics`) and Prometheus (`http://localhost:9090`), added Prometheus as a Grafana data source (`http://localhost:3000`), built a memory dashboard, imported `grafana-node-exporter-dashboard.json`, and configured the `HighCPUUsage` alert rule (`>80%` over 5 minutes).

```bash
cat /etc/prometheus/prometheus.yml | grep scrape_configs -A100
cat ~/challenges/02/alert_rules.yml
sudo cp ~/challenges/02/alert_rules.yml /etc/prometheus/.
sudo vim /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
sudo systemctl status prometheus --no-pager -n 0
```

*PromQL queries used:*
```promql
node_memory_Active_bytes{job="node"}
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

### Objective 2: Implement Logging Using the ELK Stack
Configured Logstash (`access.conf`) to ingest JSON logs from `/var/log/access.log` into Elasticsearch (`http://localhost:9200`), verified the `access` index, created an `access*` index pattern in Kibana (`http://localhost:5601`), and built the `Webserver Access` dashboard visualizing median `response_time_ms`.

```bash
tail -n2 /var/log/access.log
cat ~/challenges/03/access.conf
sudo cp ~/challenges/03/access.conf /etc/logstash/conf.d/.
sudo systemctl restart logstash
sudo systemctl status logstash --no-pager -n 0
```

### Objective 3: Set up Monitoring and Logging for Jenkins
Created and executed `MySimplePipeline` in Jenkins (`http://localhost:8080`), verified Blue Ocean output and `/prometheus/` metrics endpoint, configured Prometheus to scrape Jenkins, and imported `grafana-jenkins-dashboard.json` into Grafana.

```bash
sudo vim /etc/prometheus/prometheus.yml
sudo systemctl restart prometheus
sudo systemctl status prometheus --no-pager -n 0
```

*Jenkins scrape target added to `/etc/prometheus/prometheus.yml`:*
```yaml
  - job_name: jenkins
    static_configs:
      - targets: ['localhost:8080']
    metrics_path: '/prometheus'
```

### Objective 4: Integrate Monitoring and Logging into DevOps Pipelines
Created the `my-metrics-app` Jenkins pipeline to build a Go service, deploy it via `systemd`, automatically configure Prometheus scraping on port `2112`, and configure Logstash + Kibana ingestion for `/var/log/my-metrics-app.log`.

```bash
cat ~/challenges/05/my-metrics-app/main.go
sudo systemctl status my-metrics-app --no-pager -n 0
```

*PromQL query verified in Grafana Explore:*
```promql
myapp_processed_ops_total{job="my-metrics-app"}
```

### Objective 5: The Last Challenge
Explored unguided observability tasks in the live environment, including configuring memory usage alerts (`>80%`) and building custom Kibana request-rate visualizations.
