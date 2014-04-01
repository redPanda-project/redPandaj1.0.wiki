There are currenlty three differend types of clients.

### Super Node
Loads all messages from each node he can get. Also loads messages which are older then two weeks. This type of client uses much more CPU and bandwith. They are currently needed to maintain the history for channels.

### Normal Node
Loads all messages which aren't older then two weeks, but loads also messages which doesn't belong to me.

### Light Client
A light client only loads messages which he can decrypt and which aren't older then two weeks.