This is the root [Chat](reference-chat) class that represents a chat room.

### Subclass  

* [Object](reference-object) 

### Properties

<a id="asleep"/>

[`@property (nonatomic, readonly, assign) BOOL asleep`](#asleep)  
If user manually disconnects via [ChatEngine.disconnect](reference-chatengine#disconnect), the chat is put to `sleep`. If a connection is reestablished via [ChatEngine.reconnect](reference-chatengine#reconnect), sleep chats reconnected automatically.

<br/><br/><a id="chats"/>

[`@property (nonatomic, readonly, strong) NSDictionary<NSString *, CENChat *> *chats`](#chats)  