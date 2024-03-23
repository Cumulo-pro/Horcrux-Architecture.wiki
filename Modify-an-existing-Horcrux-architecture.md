This section explains the modification of the structure of a signers and sentinel node architecture of an already running model. Taking into account that the nodes of the first model are already running, we will prepare an additional structure and replace it on top of the previous one, with the system running.

## MODEL  
Change from a 2 sentrys & 1 signers model -> a new 3 sentrys & 3 signers model.  

### 1️⃣ Create a working directory for the new structure on your local machine  

`mkdir horcrux_model2`  
`cd horcrux_model2`  

### 2️⃣ Initialise the shared configuration for cosigners in your new working directory using the --home flag:  

Create the new _**config.yaml**_ configuration file and save it in the temporary working folder:  

`horcrux config init --node "tcp://192.168.1.100:1234" --node "tcp://192.168.1.101:1234" --node "tcp://192.168.1.102:1234" --cosigner "tcp://192.168.1.103:2222" --cosigner "tcp://192.168.1.104:2222" --cosigner "tcp://192.168.1.105:2222" --threshold 2 --grpc-timeout 1000ms --raft-timeout 1000ms --home /home/<user>/horcrux_model2`  

### 3️⃣ Re-initialise the shared configuration for co-signatories in your new working directory:

`horcrux create-ecies-shards --shards 3 --home /home/<user>/horcrux_model2`  

### 4️⃣ Re-generate the encryption keys for p2p co-signer-to-signer communications in your new working directory:

`horcrux create-ed25519-shards --chain-id <chain> --key-file ./priv_validator_key.json --threshold 2 --shards 3 --home /home/<user>/horcrux_model2`  

### 5️⃣ Prepare the new configuration folder for the signatories that will be replaced when migrating the architecture:

`mkdir .horcrux2`  
`mkdir ~/.horcrux2/state`  






