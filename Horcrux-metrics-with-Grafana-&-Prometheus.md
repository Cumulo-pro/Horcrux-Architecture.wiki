We can monitor the signing process of the signing nodes, for this we need to have the Prometheus server and Grafana installed in one of our servers.  

## ![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/6eb36129-87f1-49e3-95f9-272484c15d72)


## 1️⃣ Access the signer node to be monitored  
Modify the configuration file:  
```bash  
sudo vi .horcrux/config.yaml  
```
changes the parameter for accessing the Prometheus port  
_**debugAddr: "0.0.0.0:6001"**_

## 2️⃣ Open the Firewall port  
```bash
sudo ufw allow 6001  
```
## 3️⃣ Access to the server hosting Prometheus  
Set the scrape_interval between 1 and 3 seconds in prometheus.yml if you want to log/monitor these metrics. Note that this will take up more disk space.  
Modify the prometheus configuration file:  
```bash
sudo vi /etc/prometheus/prometheus.yml  
```
_**global:**_  
  _**scrape_interval: 3s**_  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/1d1e46ae-fafc-4263-884d-002b4b7c5bc4)

Restart the prometheus service:
```bash
sudo systemctl restart prometheus  
sudo journalctl -u prometheus -f --no-hostname -o cat  
```

## 4️⃣ Restart the node signer
```bash
sudo systemctl restart horcrux   
sudo journalctl -u horcrux -f  
```
## 5️⃣ Check the metrics directly in Prometheus of the node
Open a browser and type the ip of your signatory node with the Prometheus port:  
http://(IP):6001/  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/fcabb005-b69c-4b99-9a63-a82fcb1c409a)

## 6️⃣ Configure Grafana  

We have a Grafana configuration example available. Download the json file:
[metric_horcrux.json](https://raw.githubusercontent.com/Cumulo-pro/Horcrux-Architecture/main/grafana/metric_horcrux.json)

On the Prometheus server, modify the configuration file: 
```bash 
sudo vi /etc/prometheus/prometheus.yml  
```
- job_name: horcrux  
    static_configs:  
      - targets: ["192.168.1.103:6001" ]  
        labels: { "chain":"<CHAIN-ID>", "share":"1" }  
      - targets: ["192.168.1.104:6001" ]  
        labels: { "chain":"<CHAIN-ID>", "share":"2" }  
      - targets: ["192.168.1.105:6001" ]  
        labels: { "chain":"<CHAIN-ID>", "share":"3" }  

Restart prometheus service:  
```bash
sudo systemctl restart prometheus  
sudo journalctl -u prometheus -f --no-hostname -o cat  
```
## 7️⃣ Import the dashboard in Grafana
Dashboards > import  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/ce46774a-5e8c-43b4-ab1c-7c94714ba930)

We choose the Dashboard name and Prometheus as the data source:  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/f4c43991-cb89-4e4d-9a08-f9d063123c44)

Process completed, you can now customise your dashboard, [+ info](https://github.com/Cumulo-pro/Horcrux-Architecture/blob/main/grafana/horcrux_%20from_Cumulo-1711394399662.json):

![grafana](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/7d12fb74-bf08-49db-9674-38305004159d)


***
### METRICS from Cumulo Horcrux Dashboard

To access the dashboard metrics documentation, please visit the following link
[METRICS from Cumulo Horcrux Dashboard](https://github.com/Cumulo-pro/Horcrux-Architecture/wiki/METRICS--from-Cumulo-Horcrux-Dashboard)