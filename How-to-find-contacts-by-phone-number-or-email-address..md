This system uses phone numbers and mail addresses and does not differentiate between different types. So these class of types will be called contact identifier or short CI.

Different CIs which will be supported: mobile phone number, e-mail address (maybe more in the future).

### Introduction
The system described in this section is for exchanging a new channel (including its private keys) between Alice and Bob who don't have a common channel. We assume that both have a channel with Trent and both of them trust Trent. These channels can be group or single channels. In the case of a group channel one has to trust all of the participants or if there are multiple channels just the intersection of these channels.

### Linking between identities in redPanda to CIs
To get a suggestion for a contact, which a use has to verify, one has to setup his own CIs (for example his own phone number) in redPanda. The verification is necessary because Alice and Bob only want to trust Trent and not the friends of Trent. 
If you add a friend by QR-Code this verification isn't necessary so the CI will be trusted. But if you are invited to a new channel you have to verify every unknown user once by hand.
If Trent didn't verify Alice and Bob the exchange will not work.

