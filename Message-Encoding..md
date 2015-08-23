### Explanation of public message type. Everyone can read this byte!


Byte| Description
---|---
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
2 | image
4 | delivered
10 | control 
11 | network informations