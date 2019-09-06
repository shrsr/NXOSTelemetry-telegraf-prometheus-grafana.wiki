==Welcome to the NX-OS telemetry using telegraf, prometheus and grafana-==

===Outline:===

1. N9K and N7K are used as the source of data with appropriate NX-OS configuration.

2. CentOS is used to host the Telegraf agent which forwards the data to Prometheus also sitting on CentOS.

3. Grafana is used to view the metrics forwarded from Prometheus.

===Procedure followed for event monitoring of NX-OS:===

1. The following configuration is pushed to N9K:
 feature telemetry
 telemetry
 destination-profile
 use-vrf management
 destination-group 1
 ip address [TELEGRAF_IP] port 57000 protocol gRPC encoding GPB
 use-chunking size 4096
 sensor-group 1
 path sys/ch depth 4
 path sys/procsys depth 1
 sensor-group 2
 data-source NX-API
 path "show bgp l2vpn evpn summary"
 path "show isis adjacency"
 path "show bgp sessions"
 sensor-group 3
 data-source NX-API
 path "show interface"
 subscription 1
 dst-grp 1
 snsr-grp 1 sample-interval 10000
 snsr-grp 2 sample-interval 10000
 snsr-grp 3 sample-interval 5000

2. The following configuration is pushed to N7K:
 feature telemetry
 telemetry
 destination-profile
 use-vrf management
 destination-group 1
 ip address [TELEGRAF_IP] port 57000 protocol gRPC encoding GPB
 use-chunking size 4096
 sensor-group 1
 data-source NX-API
 path "show environment fan"
 path "show environment power"
 path "show environment temperature"
 sensor-group 2
 data-source NX-API
 path “show system uptime”
 path "show processes cpu"
 subscription 1
 dst-grp 1
 snsr-grp 1 sample-interval 10000
 snsr-grp 2 sample-interval 10000


3. Telegraf is installed on CentOS. The download and installation commands are as follows: 
 wget https://dl.influxdata.com/telegraf/releases/telegraf-1.11.4-1.x86_64.rpm
 sudo yum localinstall telegraf-1.11.4-1.x86_64.rpm

- Its configuration file: '''''telegraf.conf''''' has various plugins to choose from to forward the data. The plugins used on the '''''telegraf.conf''''' for the current procedure are - The input plugin: '''''cisco_telemetry_mdt''''' which serves as a plug point for transmitting NX-OS metrics and the output plugin: '''''prometheus_client''''' which serves as an outlet for NX-OS data to be written on Prometheus database in real time.

- Find the telegraf.conf file in the installed folder

- telegraf.conf is modified as follows:
   [[inputs.cisco_telemetry_mdt]]
   transport = "grpc"
   service_address = "SERVER IP: 57000"
   decode_nxos = true
   [[outputs.prometheus_client]]
   #Address to listen on.
   listen = “localhost:9273"

- Enable and start the service
  systemctl enable telegraf
  systemctl start telegraf

- Start telegraf using:
   telegraf -config telegraf.conf


4. Prometheus is installed on CentOS. The installation steps are as follows:
   wget https://github.com/prometheus/prometheus/releases/download/v2.8.1/prometheus-2.12.0.linux-amd64.tar.gz

- Create directories:
   mkdir /etc/prometheus
   mkdir /var/lib/prometheus

- Copy “prometheus” and “promtool” binary from the “prometheuspackage” folder to “/usr/local/bin”
   cp prometheuspackage/prometheus /usr/local/bin/
   cp prometheuspackage/promtool /usr/local/bin/

- Copy “consoles” and “console_libraries” directories from the “prometheuspackage” to “/etc/prometheus"
   cp -r prometheuspackage/consoles /etc/prometheus
   cp -r prometheuspackage/console_libraries /etc/prometheus

- Go to Prometheus downloaded location and extract it
  tar -xvzf prometheus-2.12.0.linux-amd64.tar.gz

- Create the '''''prometheus.yml''''' file
* vim was used for this procedure
  vim /etc/prometheus/prometheus.yml

- Add the following configuration to the file.
  global:
  scrape_interval: 10s
  scrape_configs:
  - job_name: 'telegraf'
  scrape_interval: 5s
  static_configs:
  - targets: [‘localhost:9273']

- The '''''prometheus.yml''''' file is now configured to receive NX-OS data from telegraf via '''''prometheus_client''''' output plugin.

- Configure the Prometheus Service File: '''''vim /etc/systemd/system/prometheus.service''''' and copy the 
following content to the file
 [Unit]
 Description=Prometheus
 Wants=network-online.target
 After=network-online.target
 [Service]
 User=root
 Group=root
 Type=simple
 ExecStart=/usr/local/bin/prometheus \
 --config.file /etc/prometheus/prometheus.yml \
 --storage.tsdb.path /var/lib/prometheus/ \
 --web.console.templates=/etc/prometheus/consoles \
 --web.console.libraries=/etc/prometheus/console_librariesv=simples
 [Install]
 WantedBy=multi-user.target

- Reload systemd and start prometheus using:
  systemctl daemon-reload
  systemctl start prometheus

- The Prometheus home page can be viewed on "localhost:9090"

5. Grafana which serves as the final reflection of NX-OS data via dashboards is started using docker on CentOS platform: 
 docker run -u root -p 3000:3000 -v grafana-storage:/var/lib/grafana grafana/grafana

- Point the browser to the port 3000 and login with username: admin and password: admin

- Create a data source  Elastic Search on Grafana by pointing the URL to "localhost:9090" and Access: Browser on the HTTP section

- Finally custom dashboards N7K and N9K are created for the data source. These custom dashboards are created based on the requirements of metrics to be monitored.