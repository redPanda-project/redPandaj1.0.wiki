## Connection establishment

Description|bytes|example
---|---|---
magic|4|k3gV - fixed
version|1|(byte) 12
nonce|8|(long) 3124151
my port| 2 (unsigned short)|59558 - default port


## Commands


What|Command (1 byte)| content (cnt bytes)| example/description
---|---|---|---
-|0||not set - reserved
get PeerList|1|0|request peerlist
peerlist|2|-|peerlist content:<br> 1. byte: count IPv4 addresses<br> 2. byte: count IPv6 addresses<br> IPv4: 4 + 2 bytes (ip blocks + port)<br>IPv6: currently realised via hack (see byte 10)
sync messages|3|-|1. Timestamp to max from both sides since when to sync. If equals to -1, means full sync. (1 long)<br> 2. Count on how much public addresses will follow. If equals to 0, means all addresses. (1 byte)<br>3. public address to sync (33 byte each) - replaced by (byte) 60?
add filter channel|60|4 bytes| my internal channel id (int) add to sync, -1 = all channels
del filter channel|62|4 bytes| my internal channel id (int) remove from sync, (here is -1 != all channels)
sync back in time|70|8 bytes| timestamp (long) where to start syncing
back Sync time set|71|8 bytes| timestamp (long) where we fineshed syncing