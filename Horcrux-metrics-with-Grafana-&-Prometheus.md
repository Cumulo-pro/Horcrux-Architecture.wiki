We can monitor the signing process of the signing nodes, for this we need to have the Prometheus server and Grafana installed in one of our servers.  

## 1️⃣ Access the signer node to be monitored  
Modify the configuration file:    
`sudo vi .horcrux/config.yaml`  

changes the parameter for accessing the Prometheus port  
_**debugAddr: "0.0.0.0:6001"**_

## 2️⃣ Open the Firewall port  
`sudo ufw allow 6001`  

## 3️⃣ Access to the server hosting Prometheus  
Set the scrape_interval between 1 and 3 seconds in prometheus.yml if you want to log/monitor these metrics. Note that this will take up more disk space.  
Modify the prometheus configuration file:  
`sudo vi /etc/prometheus/prometheus.yml`  
_**global:**_  
  _**scrape_interval: 3s**_  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/1d1e46ae-fafc-4263-884d-002b4b7c5bc4)

Restart the prometheus service:
`sudo systemctl restart prometheus`  
`sudo journalctl -u prometheus -f --no-hostname -o cat`  

## 4️⃣ Restart the node signer
`sudo systemctl restart horcrux `  
`sudo journalctl -u horcrux -f`  

## 5️⃣ Check the metrics directly in Prometheus of the node
Open a browser and type the ip of your signatory node with the Prometheus port:  
http://(IP):6001/  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/fcabb005-b69c-4b99-9a63-a82fcb1c409a)

## 6️⃣ Configure Grafana  

We have a Grafana configuration example available. Download the json file:
[metric_horcrux.json](https://raw.githubusercontent.com/Cumulo-pro/Horcrux-Architecture/main/grafana/metric_horcrux.json)

On the Prometheus server, modify the configuration file:  
`sudo vi /etc/prometheus/prometheus.yml`  

- job_name: horcrux  
    static_configs:  
      - targets: ["192.168.1.103:6001" ]  
        labels: { "chain":"<CHAIN-ID>", "share":"1" }  
      - targets: ["192.168.1.104:6001" ]  
        labels: { "chain":"<CHAIN-ID>", "share":"2" }  
      - targets: ["192.168.1.105:6001" ]  
        labels: { "chain":"<CHAIN-ID>", "share":"3" }  

Restart prometheus service:  
`sudo systemctl restart prometheus`  
`sudo journalctl -u prometheus -f --no-hostname -o cat`  

## 7️⃣ Import the dashboard in Grafana
Dashboards > import  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/ce46774a-5e8c-43b4-ab1c-7c94714ba930)

We choose the Dashboard name and Prometheus as the data source:  
![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/f4c43991-cb89-4e4d-9a08-f9d063123c44)

Process completed, you can now customise your dashboard, [+ info](https://github.com/Cumulo-pro/Horcrux-Architecture/blob/main/grafana/horcrux_%20from_Cumulo-1711394399662.json):

![grafana](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/7d12fb74-bf08-49db-9674-38305004159d)


***

## METRICS  from Cumulo horcrux Dashboard  

📈**Total Times Combined Signature is Invalid**  
`signer_error_total_invalid_signatures`  
This metric counts the total number of times the combined signature (i.e. the result of combining all individual signatures required for an operation or transaction) is invalid. This could happen for a number of reasons, such as altered data after signing, corrupted signatures or signatures that do not match the signed data.  

📈**Total Times Cosigners doesn't reach threshold**  
`signer_error_total_insufficient_cosigners`
This metric counts the total number of times the number of co-signatories does not reach the threshold necessary to validate an operation or transaction. In other words, this metric increases each time an action that requires the signature of multiple parties cannot be completed because there are not enough signatures from the required parties.  

📈**Last block height signed ** 
`signer_last_precommit_height`  
Indicates the last block height for which a precommit was signed. A precommit is a signal that a validator agrees with the state of the blockchain at that specific height and is ready to move forward.  

📈**Last precommit round to be signed**  
`signer_last_precommit_round`  
Represents the last precommit round that was signed. Rounds are iterations within the same block height to reach consensus.
0 Indicates that the last precommit round that was signed was round 0, which may imply that consensus was reached in the first round for that specific block height.  

📈**Consecutive Threshold Signature Parts Missed**  
`signer_missed_ephemeral_shares`  
This metric measures the number of consecutive times a node has failed to provide its part of the signature in a threshold signature scheme. In such schemes, multiple parties generate and share "parts" of a signature that, when combined, create a valid signature on a message or transaction. Losing ephemeral parts of the signature may indicate connectivity problems, node failures or synchronisation problems.
If all values are 0 it means that, up to the time of the last measurement, these nodes have not consecutively failed to provide their parts of the signature for any transaction. This is a positive indicator of their participation and reliability in the threshold signature generation process.  

📈**Seconds Since Last Local Ephemeral Share Sign (Should not increase beyond block time)**  
`signer_seconds_since_last_local_ephemeral_share_time`  
It measures in seconds the time elapsed since the local node generated and shared its last ephemeral signature "share". In threshold signature schemes, these ephemeral "shares" are essential to construct a valid digital signature that represents the consensus of a group. This metric is critical because a prolonged time without generating a signature share may indicate underlying problems.
Operational Normality: Since the value is relatively low, it indicates that the node is actively participating in the signature generation process and is operating within normal parameters. This is especially relevant in systems where signatures are expected on a regular and periodic basis.
Warning on Extended Times: The help associated with this metric mentions that the time should not increase beyond the block time. If the value is significantly high, this could indicate problems with connectivity, synchronisation or possible difficulties in joining consensus (e.g. problems joining the co-signer raft in systems using the Raft protocol for consensus management).  

📈**Seconds taken to get threshold of cosigners available**  
`signer_sign_block_threshold_lag_seconds{quantile="0.9"}`  
This metric summarises the time, in seconds, it takes to obtain the necessary number (threshold) of co-signatories to sign a block. Summaries provide a way to analyse the distribution of values of a metric, including quantiles.
quantile="0.9": 90% of operations are completed in 0.x seconds or less, showing that most operations are performed fairly quickly.  

📈**Seconds taken to get all cosigner signatures**  
`signer_sign_block_cosigner_lag_seconds`  
It provides details on the time required to collect all the co-signers' signatures needed to sign a block in a digital signature system or blockchain. This type of metric is valuable for assessing the efficiency and coordination between co-signers in the consensus process. Let's look at the details of this metric:  
It measures the time, in seconds, it takes to obtain all the co-signers' signatures for a block. Unlike the previous metric, which focused on reaching the minimum threshold needed to proceed, this metric focuses on the total time to collect all required signatures, providing a complete picture of the signing process.  

📈**Time taken to get cosigner signature**  
`signer_cosigner_sign_lag_seconds{quantile="0.9"}`  
This Prometheus metric provides information on the time it takes to obtain signatures from cosigners in a blockchain signature process or similar system. The metric is broken down by peerid, allowing the performance of each cosigner to be analysed individually.  

📈**Total Times Signer is Raft Leader**  
`signer_total_raft_leader`  
Counts the total number of times the signatory has been the leader in the Raft cluster. In Raft, the leader is responsible for managing consensus and coordinating updates to the shared state among all nodes in the cluster.  

📈**Total Raft Leader Election Timeout**  
`signer_total_raft_leader_election_timeout`  
Counts the total number of times the Raft leader has failed to be elected due to lack of peers or failure to reach consensus in the expected time.
0 This indicates that there have been no failures to elect the leader due to lack of peers, which is a sign of stability in the Raft cluster.  

📈**Total Signer Raft Not Leader**
`signer_total_raft_not_leader`  
Shows the total number of times the signatory has not been the leader and therefore acted as a proxy sending signatures to the Raft leader.

📈**Total number of TCP connection attempts to sentinel nodes**  
`signer_total_sentry_connect_tries` 
Counts the total number of TCP connection attempts to sentinel nodes. Sentinels are nodes used to protect validators from direct attacks, acting as a proxy between the validator and the rest of the network.  
Unlike the signer_sentry_connect_tries metric, which counts consecutive attempts, this metric accumulates all attempts from a given starting point, without restarting with each successful connection. A high count on this metric may indicate frequent restarts of a validator or ongoing connection problems.  

📈**Consecutive number of TCP connection attempts to sentinel nodes**  
`signer_sentry_connect_tries` Counts the consecutive number of times a TCP connection has been attempted. A high count on this metric may indicate that the validator (or "signer") has been restarted several times, as each restart may result in repeated attempts to connect.  
This metric is useful for monitoring and diagnosing connection and node stability problems within an infrastructure using TCP connections, especially in environments where connection stability is critical.  

