## Last block height signed
_signer_last_precommit_height_  

Indicates the last block height for which a precommit was signed. A precommit is a signal that a validator agrees with the state of the blockchain at that specific height and is ready to move forward.

Value: nº block height  

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/fc228ac9-6f2e-499d-bc1f-f6609a8cfbe2)

## Last precommit round to be signed
_signer_last_precommit_round_  

Represents the last precommit round that was signed. Rounds are iterations within the same block height to reach consensus.
0 Indicates that the last precommit round that was signed was round 0, which may imply that consensus was reached in the first round for that specific block height.

Value:nº rounds conducted to reach consensus

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/645ca0f9-7986-46d3-8555-8b9f8818eada)

## Consecutive Threshold Signature Parts Missed
_signer_missed_ephemeral_shares_  

Number of consecutive times a node has failed to provide its part of the signature in a threshold signature scheme. In these schemes, multiple parties generate and share "parts" of a signature that, when combined, create a valid signature on a message or transaction. The loss of ephemeral parts of the signature may indicate connectivity problems, node failures or synchronisation problems.
Increasing metrics here indicate signing leader isn't able to get a response from the other nodes in the cluster.

Value:nº consecutive times a node has failed to provide its part of the signature

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/7fd6e11e-cbf3-4a7e-a1fc-5b891d9e3602)

## Time Last Threshold-Share Sign
_signer_seconds_since_last_local_ephemeral_share_time_  

Measures the number of seconds elapsed since the last time an ephemeral share was signed locally.
This metric is critical because a prolonged time without generating a shared signature may indicate underlying problems.  If the value is significantly high, it could indicate problems with connectivity, synchronisation or possible difficulties in joining the consensus.  
It should not exceed the blocking time of the chain.

Value: Time in seconds since the last time an ephemeral action was signed. 

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/65423252-b6b1-42e2-8fa8-0b4290e59ea1)

## Error Total Insufficient Cosigners
_signer_error_total_insufficient_cosigners_  

Counts the total number of times the number of co-signatories does not reach the threshold necessary to validate an operation or transaction. In other words, this metric increases each time an action that requires the signature of multiple parties cannot be completed because there are not enough signatures from the required parties.

Value: number of times of non-validated transactions

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/dbccc089-585c-4cc2-8503-a2640121d5e1)

## Error Total Invalid Signatures
_signer_error_total_invalid_signatures_  

Total number of times the combined signature is invalid. Information on the total number of times the combined signatures resulting from signature operations are invalid. In this case, the ideal value of the metric is 0, indicating that no errors have been recorded at the time of measurement.

Value: Number of times a specific error related to the invalidity of the combined signatures occurs.

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/b71bda62-4b5e-4f6e-9070-6b848f612c27)

## Total Nonces Requested When Cache is Drained
_signer_total_drained_nonce_cache_  

Total count of times nonces (one-time numbers) have been requested when the node's nonces cache is exhausted.
When a node's nonces cache is exhausted, it may indicate a high volume of transactions or activity on the node, leading to frequent requests for nonces.

Value: Total count of times nonces have been requested 

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/dd62080d-ee16-4cad-98b5-b003500d4d1a)

## Total Parts of Ephemeral Signatures Lost
_signer_total_missed_ephemeral_shares_

Total count of times parts of the ephemeral signature have been lost in a threshold signature scheme. Loss of ephemeral parts of the signature may indicate connectivity problems, node failures or synchronisation problems in the blockchain system.

Value: count of times parts of the ephemeral signature have been lost

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/59e05bc4-0904-4101-9d22-e27c498c9543)

## Time taken to get all cosigner signatures
_signer_sign_block_cosigner_lag_seconds_  

Time taken to obtain all the co-signatories' signatures required for a block. This metric focuses on the total time to collect all required signatures, providing a complete picture of the signing process.
The lower these values, the faster the availability threshold is reached.
This metric is only available in the Leader and will report 'NaN' in the trackers.  
Value: seconds, which it takes to obtain the signatures of all co-signatories of a block.  

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/9bff4023-859c-4962-a011-35a57afb7350)

## Time Threshold of cosigners available
_signer_sign_block_threshold_lag_seconds_  

This metric summarises the time, in seconds, it takes to obtain the necessary number (threshold) of co-signatories to sign a block. 90% of transactions should be completed in 0.x seconds or less.
It is crucial that the cluster reaches the availability threshold in a short time to ensure efficient and secure operation of the blockchain system.  
Value: time needed, in seconds, to acquire the required number of cosignatories

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/a02dd9d4-bad6-4f11-ae7e-bcd10da3760a)

## Time cosigner signature
_signer_cosigner_sign_lag_seconds_  
Time taken to sign a cosigner, sorted by peerid and quantiles.  High numbers may indicate a high latency link or a saturated resource. This metric is only available on the leader and will report 'NaN' on the followers.  
Value: time taken to sign a cosigner in seconds

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/d5dc2961-376c-4ea1-a908-259d1b44f18a)

## Total Times Signatory is NOT a Raft Leader
_signer_total_raft_not_leader_  
Total number of times the signatory has not acted as a leader in the Raft consensus algorithm and has delegated the signing process to the Raft leader.
This metric provides information on the signatory's participation in the signing process when it is not the Raft leader. A significant count of this metric may indicate that the signatory is not frequently chosen as the Raft leader or that there is a high level of delegation of signing to the Raft leader in the system.

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/293fa18d-3e26-4490-b2bd-b56c60bf735c)

## Time Since Last Precommit
_signer_seconds_since_last_precommit_  
Useful for Signature Co-Signer Node, Single Signature
It measures in seconds the time elapsed since the last precommit. It is useful especially for nodes acting as Co-Signers or in single signer systems.  
Value: seconds elapsed since the last precommit.

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/a0eb1232-03fc-4941-a2f3-70f8d899201e)

## Time Since Last Prevote
_signer_seconds_since_last_prevote_  
Measures in seconds the time elapsed since the last prevote. It is useful especially for nodes acting as Co-Signers or in systems with a single signer, it can be useful to understand the activity and behaviour of the node in the pre-signing voting process.  
Value: seconds since the last pre-vote was held

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/cffa7548-f3b6-429e-9b21-78f4a6e77bbd)

## Time Since Last Local Finish Sign
_signer_seconds_since_last_local_sign_finish_time_  
Measures in seconds the time elapsed since the last local signature was completed. This value must remain below 2 times the block time.
Value: seconds since the last local signature was completed

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/c709f2be-f173-4b7c-b915-20273441c27d)

## Time Since Last Local Start Sign
_signer_seconds_since_last_local_sign_start_time_  
Measures in seconds the time elapsed since the last local signature was initiated. It is important to note that this value may increase beyond the block time, but is rarely significant. While this value can be useful for monitoring system performance and behaviour, it is rarely a critical indicator and therefore may not require immediate attention unless an unusual or abnormal pattern of behaviour is observed.  
Value: in seconds the time elapsed since the last local signature was initiated.

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/ff062b3d-68ef-4aa7-9ef4-3617dc3117e0)

## Total Times Signer is Raft Leader
_signer_total_raft_leader_  
Total number of times the signatory has acted as a leader in the Raft consensus algorithm.
Monitoring this metric can provide information on the stability and health of the consensus process in the blockchain system, as well as on the performance and participation of the node as a leader in the Raft algorithm.  

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/94e6a53d-bb61-4fb7-84d8-a60d116ba291)

## Raft Apply
_horcrux_raft_apply_  
This is a counter that records the number of times registration entries are correctly applied in the Horcrux system using the Raft consensus algorithm.

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/28b1cde0-1677-4dad-8ee6-c4abcbe1372b)

**Total Raft Leader Election Failures**  
_signer_total_raft_leader_election_timeout_  
Total number of times the Raft leader has failed an election due to lack of available peers in the system.
If a node attempts to become a leader but does not receive responses from enough peers within the allotted timeout, a leader election failure occurs. This type of failure can occur due to connectivity problems, loss of messages or unavailability of other nodes in the system.

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/3db43cff-f52c-4a99-a182-2de2f4b42453)

## Consecutive Sentry Connect Retries
_signer_sentry_connect_tries_  
Watch 'signer_sentry_connect_tries' for any increase which indicates retry attempts to reach your sentry.
If 'signer_total_sentry_connect_tries' is significant, it can indicate network or server issues.

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/736cda60-7ec8-48f0-89f8-1f62a38c6341)

## Consecutive number of TCP connection attempts to sentinel nodes
_signer_sentry_connect_tries_   
Counts the consecutive number of times a TCP connection has been attempted. A high count on this metric may indicate that the validator (or "signer") has been restarted several times, as each restart may result in repeated attempts to connect.
This metric is useful for monitoring and diagnosing connection and node stability problems within an infrastructure using TCP connections, especially in environments where connection stability is critical.

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/3fb73d63-bd5e-4ce6-bd89-3f1fab2cf624)

## Total number of TCP connection attempts to sentinel nodes
_signer_total_sentry_connect_tries_  
Counts the total number of TCP connection attempts to sentinel nodes. Sentinels are nodes used to protect validators from direct attacks, acting as a proxy between the validator and the rest of the network.
Unlike the signer_sentry_connect_tries metric, which counts consecutive attempts, this metric accumulates all attempts from a given starting point, without restarting with each successful connection. A high count on this metric may indicate frequent restarts of a validator or ongoing connection problems.

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/4ab6608f-f1c9-494c-956b-53d0c30c1dd0)





