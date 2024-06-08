## # Last block height signed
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
_signer_last_precommit_round_  

Number of consecutive times a node has failed to provide its part of the signature in a threshold signature scheme. In these schemes, multiple parties generate and share "parts" of a signature that, when combined, create a valid signature on a message or transaction. The loss of ephemeral parts of the signature may indicate connectivity problems, node failures or synchronisation problems.
Increasing metrics here indicate signing leader isn't able to get a response from the other nodes in the cluster.

Value:nº consecutive times a node has failed to provide its part of the signature

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/cd1b068a-c1b3-4ae5-ad17-d1fc9809e246)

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

![image](https://github.com/Cumulo-pro/Horcrux-Architecture/assets/2853158/a9c41166-e1b7-43c2-bbdd-829c8ed10d31)
