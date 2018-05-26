# CENSession

It is possible to synchronize all chats list change for local user represented by [Me](reference-me) using sessions. So, each time when one of devices where user authorized, join new chat or leave some - this events will be synchronized across all other online devices.  

Synchronization disabled by default and if required, can be enabled by setting [Configuration.synchronizeSession](reference-configuration#synchronizesession) to **YES**.  


### Events

<a id="event-group-restored"/>

[`$.group.restored`](#event-group-restored)  
Fired when a [Chat](#reference-chat) has been created within ChatEngine.

#### EXAMPLE

```objc
self.client.on(@"$.created.chat", ^(CENChat *chat) {
    NSLog(@"Chat was created: %@", chat);
});
```


<br/><br/><a id="event-created-me"/>

[`$.created.me`](#event-created-me)  
Fired when a [Me](#reference-me) has been created within ChatEngine.

#### EXAMPLE

```objc
self.client.on(@"$.created.me", ^(CENMe *me) {
    NSLog(@"Me was created: %@", me);
});
```
