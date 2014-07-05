## Connection esteblishment

Description|bytes|example
---|---|---
magic|4|k3gV
version|1|(byte) 12
nonce|8|(long) 3124151
my port| 2 (unsigned short)|59558


## Commands


What|Command (1 byte)| content (cnt bytes)| example/description
---|---|---|---
-|0||not set - reserved
get PeerList|1|0|request peerlist