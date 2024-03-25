### 1️⃣ Access the following information  

✔️ View the current version of horcrux:  
`horcrux version`  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/70bf48e7-c945-468a-bd1d-095ec11ec6c1)

✔️ Info about the current leader:  
`horcrux leader`  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/63ca6fbb-c5f5-4385-bed9-9538effcd818)

### 2️⃣ Perform the update on the two **non-leading** signer nodes.  
`sudo systemctl stop horcrux`   
`wget https://github.com/strangelove-ventures/horcrux/releases/download/v3.2.3/horcrux_linux-amd64`  
`mv horcrux_linux-amd64 horcrux`  
`sudo cp horcrux /usr/bin/`  
`sudo cp horcrux /usr/local/sbin/horcrux`  

✔️ Restart the service:  
`sudo systemctl restart horcrux`  
`sudo journalctl -u horcrux -f`  

### 3️⃣ Change the **current leader** to one of the signers that have already been updated.  
`horcrux elect 2`  

### 4️⃣ Once you have changed leaders, repeat step 2️⃣ with the last node.

Restart the node and change the leader again if you want to
