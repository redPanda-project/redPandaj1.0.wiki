## Connection establishment

Description|bytes|example
---|---|---
magic|4|k3gV - fixed
version|1|(byte) 12
nonce|8|(long) 3124151
my port| 2 (unsigned short)|59558 - default port

The **nonce** is calculated from the identity of the node.
This **version** code is for a hard forked protocol version if they get incompatible; nodes can only connect if this version is the same.

# Establish a secure connection.
**This part is currently in discussion between the developers.**

The main aspects for secure connections to other nodes is to ensure the identity of the communication partner and to encrypt the communication to reduce meta-data leak. Messages are end-to-end encrypted and thus the content can not be leaked if the node communication is insecure in any way.

Identities are an important factor for the network since they are used to trust nodes. This trust is given by my communication partners (see whitepaper for more information).

The encryption of the streams between two nodes is done via **AES-256-CBC**. Since we do not want to use message authentication for the streams to reduce data usage, we have to choose new keys frequently. Otherwise the private key may be guessed by a man-in-the-middle attack, which can easily be initialized due to our design of the network.
For the key exchange we use **elliptic curve diffie hellman** and sign the hole header with our identity which is given by an ECKey (see ECKey class) like in the case of signing messages.

If we see a nonce we do not know, we request the associated key.

Then we can request a public ECDH key for the secured connection.
The response should contain the following:
- public ECDH key
- IP address(es) of node
- signature (72 bytes)

For every new connection there should be used a newly generated ECDH key-pair. **Maybe** we can only exchange a new key-pair every 20 establishments and use a pre-calculated initial vector if the old key-pair is still valid. For this it should be enough to only change one of the ECDH key-pairs, since then the shared secret already differs from the old one.

The IP address is required to prevent man-in-the-middle attacks which initialize a connection to interrupt a already established connection. Thus, if the IP is not convenient the connection should be dropped.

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