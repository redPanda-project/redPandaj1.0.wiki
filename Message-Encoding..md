### Explanation of public message type. Everyone can read this byte!


Byte| Description
---|---
0 | block - contains all necessary messages with public type 20 which are older than this message so they can be deleted
1 | stick
20 | normal text message, delivered message, information message (will be **deleted** after each block)
21 | image message (will be **kept** after each block)
51 | control message
>= 100 | low priority messages

stick message has no content!

### Explanation of private message type. Encrypted with private channel key.


Byte| Description
---|---
0 | text 
1 | block
2 | image
4 | delivered
10 | control 
11 | network informations
12 | exchange of phone numbers (bundled names with hashes of phone numbers)
13 | request channel key based on phone number (use identity to identify the person who has to fullfill the request and a part number and max part number. So the new key can be spread over multiple channels and increases the trust level of the channel).
14 | response to a channel key request with key bytes and part number (including my identity)