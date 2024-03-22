# Horcrux Installation and Usage Guide

## Enhancing Security and Availability in CometBFT Environments with Multi-Party Computation

Horcrux is a multi-party-computation (MPC) signing service for CometBFT nodes. It enhances security and availability by distributing private keys among multiple nodes, thereby preventing double signing and improving performance. The project also introduces Raft for leader election and consensus. In summary, Horcrux is a tool that elevates the security and availability of validation infrastructure in CometBFT environments.

This guide is intended for Validator operators and outlines the usage of Horcrux as a remote signing cluster with three nodes to enhance both high availability and security. This approach eliminates single points of failure and strengthens the security of the validator's signing keys.

+info [https://github.com/strangelove-ventures/horcrux](https://github.com/strangelove-ventures/horcrux)

***

### INITIAL MODEL 
3 Sentry Nodes & 3 Signer Nodes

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
- SIGNERS open port 2222, close all ports except SSH and prometheus.  
- SENTRYS should expose :1234 (private validation port) to SIGNERS, but not to the open Internet.
  26656 port (p2p) to the open Internet

## INSTALLING horcrux

Run the following on your local machine. If you are using the binary on the co-signers instead of the container image, run it on each virtual machine on the co-signer node as well.

✔️ Create a working directory:  
`mkdir horcruxChain`  
`cd horcruxChain`

Install the las release:  
`wget https://github.com/strangelove-ventures/horcrux/releases/download/v3.2.3/horcrux_linux-amd64`  
`mv horcrux_linux-amd64 horcrux`  
`sudo cp horcrux /usr/bin/`  
`sudo cp horcrux /usr/local/sbin/horcrux`  

Fix permissions error:  
`sudo chmod +x /usr/bin/horcrux`  
`sudo chmod +x /usr/local/sbin/horcrux`  

Initialise the shared configuration for the co-signers on your local machine:  
`horcrux config init --node "tcp://192.168.1.100:1234" --node "tcp://192.168.1.101:1234" --node "tcp://192.168.1.102:1234" --cosigner "tcp://192.168.1.103:2222" --cosigner "tcp://192.168.1.104:2222" --cosigner "tcp://192.168.1.105:2222" --threshold 2 --grpc-timeout 1000ms --raft-timeout 1000ms`

Generate communication encryption keys:   
`horcrux create-ecies-shards --shards 3`  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/e69f6aed-f2df-403e-8564-7bc9c73746f8)

files generated  
`ls -R`  
_./cosigner_1:_  
   _ecies_keys.json_  
_./cosigner_2:_  
   _ecies_keys.json_  
_./cosigner_3:_  
   _ecies_keys.json_  

Fragments the priv_validator_key.json:
Copy the **priv_validator_key.json** file from the validator node into your horcruxChain working directory. 
CAUTION: this is a delicate operation and must be done safely.

`horcrux create-ed25519-shards --chain-id <chain-id> --key-file ./priv_validator_key.json --threshold 2 --shards 3 `  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/a93f55cc-1f6f-4528-9acd-d5d51d8ea40d)

files generated  
`ls –R`  
_./cosigner_1:_  
_cosmoshub-4_shard.json  ecies_keys.json_  
_./cosigner_2:_  
_cosmoshub-4_shard.json  ecies_keys.json_  
_./cosigner_3:_  
_cosmoshub-4_shard.json  ecies_keys.json_  

Now move your priv_validator_key.json to a safe location as we no longer need it.

## PREPARATION OF THE SIGNERS  
Each Signer must have the horcrux.service installed.  

### SystemD

Create the horcrux.service:
`sudo tee /etc/systemd/system/horcrux.service > /dev/null << EOF`  
`[Unit]`  
`Description=MPC Signer node`  
`After=network-online.target`  
`[Service]`  
`User=$USER`  
`WorkingDirectory=/home/$USER`  
`ExecStart=$(which horcrux) start`  
`Restart=on-failure`  
`RestartSec=3`  
`LimitNOFILE=4096`  
`[Install]`  
`WantedBy=multi-user.target`  
`EOF`  

`sudo systemctl daemon-reload`  
`sudo systemctl enable horcrux.service`  
`sudo systemctl status horcrux.service`  

### Config files  
The files must be moved to their corresponding signatory nodes in the ~/.horcrux/ directory. 

Each of the signatory nodes will have to have the following configuration files:
~/.horcrux/

