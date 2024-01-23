Use this commands to Install Prometheus:

***

```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.30.3/prometheus-2.30.3.linux-amd64.tar.gz
```
```bash
tar xvfz prometheus-2.30.3.linux-amd64.tar.gz
```
```bash
sudo mv prometheus-2.30.3.linux-amd64 /opt/prometheus
```
```bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo chown -R prometheus:prometheus /opt/prometheus
```
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
```
```bash
cd /opt/prometheus
sudo -u prometheus ./prometheus --config.file=prometheus.yml
```
```shell
[Unit]
After=network-online.target

[Service]
Type=simple
ExecStart=/opt/prometheus/prometheus --config.file=/opt/prometheus/prometheus.yml

[Install]
WantedBy=default.target
```
```shell
sudo systemctl enable prometheus
sudo systemctl start prometheus
```
***
