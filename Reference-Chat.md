This is the root [Chat](reference-chat) class that represents a chat room.

### Subclass  

* [Object](reference-object) 

### Properties

<a id="asleep"/>

[`@property (nonatomic, readonly, assign) BOOL asleep`](#asleep)  
If user manually disconnects via [ChatEngine.disconnect](reference-chatengine#disconnect), the chat is put to `sleep`. If a connection is reestablished via [ChatEngine.reconnect](reference-chatengine#reconnect), sleep chats reconnected automatically.

<br/><br/><a id="channel"/>

[`@property (nonatomic, readonly, copy) NSString *channel`](#channel)  
See: [PubNub Channels](https://support.pubnub.com/support/solutions/articles/14000045182-what-is-a-channel-)  
A string identifier for the Chat room. Any chat with an identical channel will be able to communicate with one another.  

<br/><br/><a id="connected"/>

[`@property (nonatomic, readonly, assign) BOOL connected`](#connected)  
Boolean value that indicates of the Chat is connected to the network.  

<br/><br/><a id="hasconnected"/>

[`@property (nonatomic, readonly, assign) BOOL hasConnected`](#hasconnected)  
Keep a record if we've every successfully connected to this chat before.  

<br/><br/><a id="isprivate"/>

[`@property (nonatomic, readonly, assign, getter=isPrivate) BOOL private`](#isprivate)  
Excludes all users from reading or writing to the chat unless they have been explicitly invited via [Chat.invite](#invite).  

<br/><br/><a id="meta"/>

[`@property (nonatomic, readonly, copy) NSDictionary *meta`](#meta)  
Chat metadata persisted on the server. Useful for storing things like the name and description. Call [Chat.update](#update) to update remote information.  
To enabled meta information synchronization, make sure to enable it with [Configuration.enableMeta](reference-configuration#enablemeta).  

<br/><br/><a id="name"/>

[`@property (nonatomic, readonly, copy) NSString *name`](#name)  
Name of channel which has been passed during instance initialization.  

<br/><br/><a id="users"/>

[`@property (nonatomic, readonly, strong) NSDictionary<NSString *, CENUser *> *users`](#users)  
A list of users in this [Chat](reference-chat). Automatically keep in sync as users join and leave the chat. Use [$.join](event-join) and related events to get notified when this changes.  

### Methods


