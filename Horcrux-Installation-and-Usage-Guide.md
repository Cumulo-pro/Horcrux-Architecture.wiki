
This guide is intended for Validator operators and outlines the usage of Horcrux as a remote signing cluster with three nodes to enhance both high availability and security. This approach eliminates single points of failure and strengthens the security of the validator's signing keys.

+info [https://github.com/strangelove-ventures/horcrux](https://github.com/strangelove-ventures/horcrux)

***

### INITIAL MODEL 
3 Sentry Nodes & 3 Signer Nodes

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/941e45ed-25ca-44f2-a6b9-18535db088f0)

* Sentry Nodes: Baremetal with the chain's requirements
* Signer Nodes: VPS 4 vCore/ 4 GB/ 80 GB SSD NVMe/ 1 Gb/s

| Type   | Server      | IP              | Open Port |
|--------|-------------|-----------------|-----------|
| Sentry 1| Baremetal   | 192.168.1.100   | 1234      |
| Sentry 2| Baremetal   | 192.168.1.101   | 1234      |
| Sentry 3| Baremetal   | 192.168.1.102   | 1234      |
| Signer 1| VPS         | 192.168.1.103   | 2222      |
| Signer 2| VPS         | 192.168.1.104   | 2222      |
| Signer 3| VPS         | 192.168.1.105   | 2222      |

#### Port configuration
&nbsp;&nbsp;- SIGNERS open port 2222, close all ports except SSH and prometheus.  
&nbsp;&nbsp;- SENTRYS should expose :1234 (private validation port) to SIGNERS, but not to the open Internet.
  26656 port (p2p) to the open Internet

## 1️⃣INSTALLING horcrux

Run the following on your local machine. If you are using the binary on the co-signers instead of the container image, run it on each virtual machine on the co-signer node as well.

✔️ Create a working directory:  
```bash
mkdir horcruxChain  
cd horcruxChain
```

✔️Install the las release:  
```bash
wget https://github.com/strangelove-ventures/horcrux/releases/download/v3.2.3/horcrux_linux-amd64  
mv horcrux_linux-amd64 horcrux  
sudo cp horcrux /usr/bin/  
sudo cp horcrux /usr/local/sbin/horcrux  
```

✔️Fix permissions error:  
```bash
sudo chmod +x /usr/bin/horcrux  
sudo chmod +x /usr/local/sbin/horcrux  
```

## 2️⃣ INITIALIZE horcrux

✔️Initialise the shared configuration for the co-signers on your local machine:
  
```bash
horcrux config init --node "tcp://192.168.1.100:1234" --node "tcp://192.168.1.101:1234" --node "tcp://192.168.1.102:1234" --cosigner "tcp://192.168.1.103:2222" --cosigner "tcp://192.168.1.104:2222" --cosigner "tcp://192.168.1.105:2222" --threshold 2 --grpc-timeout 1000ms --raft-timeout 1000ms
```

✔️Generate encryption keys for p2p co-signer-to-signer communications:   
```bash
horcrux create-ecies-shards --shards 3  
```
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/e69f6aed-f2df-403e-8564-7bc9c73746f8)

files generated  
```bash
ls -R  
```
&nbsp;&nbsp;_./cosigner_1:_  
  &nbsp;&nbsp;&nbsp;&nbsp; _ecies_keys.json_  
&nbsp;&nbsp;_./cosigner_2:_  
   &nbsp;&nbsp;&nbsp;&nbsp;_ecies_keys.json_  
&nbsp;&nbsp;_./cosigner_3:_  
  &nbsp;&nbsp;&nbsp;&nbsp; _ecies_keys.json_  

✔️Fragments the priv_validator_key.json:
Copy the **priv_validator_key.json** file from the validator node into your horcruxChain working directory. 
 
❗️CAUTION: this is a delicate operation and must be done safely.
```bash
horcrux create-ed25519-shards --chain-id <chain-id> --key-file ./priv_validator_key.json --threshold 2 --shards 3   
```

files generated  
```bash
ls –R  
```  
&nbsp;&nbsp;_./cosigner_1:_  
&nbsp;&nbsp;&nbsp;&nbsp;_<CHAIN_ID>_shard.json  ecies_keys.json_  
&nbsp;&nbsp;_./cosigner_2:_  
&nbsp;&nbsp;&nbsp;&nbsp;_<CHAIN_ID>_shard.json  ecies_keys.json_  
&nbsp;&nbsp;_./cosigner_3:_  
&nbsp;&nbsp;&nbsp;&nbsp;_<CHAIN_ID>_shard.json  ecies_keys.json_  

The contents of the configuration files up to this step are:  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/ebb835b7-49b0-4fad-b738-e9aeb8d38137)

✔️Now move your priv_validator_key.json to a safe location as we no longer need it.

## 3️⃣ PREPARATION OF THE SIGNERS  
Each Signer must have the **horcrux.service** installed.  

### SystemD

✔️Create the horcrux.service:
```bash
sudo tee /etc/systemd/system/horcrux.service > /dev/null << EOF  
[Unit]  
Description=MPC Signer node  
After=network-online.target  
[Service]  
User=$USER  
WorkingDirectory=/home/$USER  
ExecStart=$(which horcrux) start  
Restart=on-failure  
RestartSec=3  
LimitNOFILE=4096  
[Install]  
WantedBy=multi-user.target  
EOF  
``` 

✔️activate the service:   
```bash
sudo systemctl daemon-reload  
sudo systemctl enable horcrux.service  
sudo systemctl status horcrux.service  
``` 
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/e6d0bb93-fcfc-45f6-8acf-fc2e02fcfee6)

### Config files  
The files must be moved to their corresponding signatory nodes in the ~/.horcrux/ directory.  
❗️It is important that each cosigner's files are placed correctly on the corresponding cosigner's node in the initial init order (see node/ips distribution table).

Each of the signatory nodes will have to have the following configuration files:
~/.horcrux/  
   &nbsp;&nbsp;&nbsp;&nbsp;config.yaml  
   &nbsp;&nbsp;&nbsp;&nbsp;ecies_keys.json  
   &nbsp;&nbsp;&nbsp;&nbsp;<CHAIN_ID>_shard.json  
   &nbsp;&nbsp;&nbsp;&nbsp;/state  
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<CHAIN_ID>_priv_validator_state.json  

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/d4453092-cdcd-4e21-a7b3-c6f626eacadd)

## 4️⃣  Share the state of consensus among the signatories

You need to share the content of the $NODE_HOME/data/priv_validator_state.json file.
This file represents the last time your validator key was used to sign by consensus and acts as a "maximum limit" flag to prevent your validator from double signing.

✔️ Stop the validator node and ❗️ONLY after it stops open the priv_validator_state.json file and check the "height" number.

At the validator node:  
```bash
sudo systemctl stop <noded>  
cat .<NODE_HOME>/data/priv_validator_state.json 
```

Example:  
_{_  
  &nbsp;&nbsp; _"height": "**361402**",_  
  &nbsp;&nbsp; _"round": 0,_  
  &nbsp;&nbsp;_"step": 3,_  
  &nbsp;&nbsp;_"signature": "IEOS7EJ8C6ZZxwwXiGeMhoO8mwtgTiq6VPR/F1cpLZuz0ZvUZdsgQjTt0GniAIgosfEjC5izKw4Nvvs3ZIceAw==",_   
  &nbsp;&nbsp; _"signbytes": "6B080211BA8305000000000022480A205D4E1F722F53A3FD9E0D28639D7CE7B588338570EBA5C340687C30609C47BCA41224080112208283B6E16BEA46797F8AD4EE0ACE424AC7A4827202446B2D56E7F4438541B7BD2A0C08E4ACE28B0610CCD0AC830232066A756E6F2D31"_  
_}_  

✔️You will need to replace the contents of _~/.horcrux/state/<CHAIN_ID>_priv_validator_state.json_ each signing node with a truncated and slightly modified version of the file. Note especially the "**round**" value:

{  
 &nbsp;&nbsp; "height": "**361402**",  
 &nbsp;&nbsp; "round": "0",  
 &nbsp;&nbsp;"step": 3  
}  

## 5️⃣ Start the co-signatory group.
✔️Once you have all the co-signatory nodes fully configured, it is time to start them. Start them all at approximately the same time:  
```bash
sudo systemctl start horcrux   
sudo journalctl -u horcrux -f  
```

The signer will continue to try to communicate with the sentinels until we activate the listener of the sentinel's priv_validator in the next step. 

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/bbe08d62-ffa1-472a-a6d1-5014eb1fa6f7)

## 6️⃣ Configure and start Sentinel nodes 
✔️On each node, enable the private validator detector and verify the configuration changes with the following commands:  
```bash
sed -i 's#priv_validator_laddr = ""#priv_validator_laddr = "tcp://0.0.0.0:1234"#g' .<NODE_HOME>/config/config.toml  
cat .<NODE_HOME>/config/config.toml | grep priv_validator_laddr  
```
_priv_validator_laddr = "tcp://0.0.0.0:1234"_  

❗️ FOR ALL RUNNING NODES IN THE CLUSTER, MAKE SURE YOU ARE USING priv_validator_laddr = "0.0.0.0.0:1234" AND REMOVE THE ORIGINAL priv_validator_key.json FROM ALL NODES. 

✔️start Sentinel nodes 
```bash
sudo systemctl restart {node_service} && journalctl -u {node_service} -f  
```

✔️check Horcrux logs:
```bash
sudo journalctl -u horcrux -f
```  

If all goes well, you will see something like this:  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/1d0cca8e-7d8a-4613-b861-40e5d2010408)
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/f3219194-c104-4dfb-8c19-cdb457ead2a4)

