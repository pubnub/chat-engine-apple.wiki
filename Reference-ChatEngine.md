### Subclass  

* [Emitter](reference-emitter)  

### Properties

<a id="chat"/>

[`@property (nonatomic, readonly, strong) CENChatBuilderInterface * (^Chat)(void)`](#chat)  
Property provide access to builder which allow create or fetch [chat](reference-chat). `create()` API will instantiate new [Chat](reference-chat) instance, or returns an existing instance if chat has already been created.  

#### PARAMETERS

Next parameters can be passed to builder:  

| Name          | Type         | Attributes | Description |
|:-------------:|:------------:|:----------:| ----------- |
| `name`        | NSString     | optional   | Chat name.<br/>**Default:** Random unixtimestamp-based name.  |  
| `private`     | BOOL         | optional   | Whether chat require owner's authorization to get access to it or not.<br/>Public chat(s) can be accessed by any user, but `private` require it's owner to grant access rights to read and write.<br/>**Default:** `NO` |  
| `autoConnect` | BOOL         | optional   | Whether chat should start receive updates on creation or not.<br/>If set to `YES`, [ChatEngine](reference-chatengine) will subscribe for real-time updates after chat instance will be created.<br/>**Default:** `YES` |  
| `meta`        | NSDictionary | optional   | Reference on meta data which should be appended to created [chat](reference-chat).<br/>This option require to set `enableMeta` to `YES` in [CENConfiguration](reference-configuration) which used for [ChatEngine](reference-chatengine) configuration.  |  
| `group`       | NSString     | optional   | Chat(s) aggregation group name. Available values descrived by [this](reference-structure-chat-groups) structure<br/>**Default:** `custom`.  |  

All `optional` parameters can be omitted from API call (API use builder pattern to provide flexibility).   

#### EXAMPLE

```objc
CENConfiguration *configuration = [CENConfiguration configurationWithPublishKey:@"demo-36" subscribeKey:@"demo-36"];
self.client = [CENChatEngine clientWithConfiguration:configuration];
self.client.once(@"$.ready", ^(CENMe *me) {
    CENChat *chat = self.client.Chat().name(@"lobby").create();
});
// .....
// Find public chat instance with 'lobby' name.
CENChat *chat = self.client.Chat().name(@"lobby").get();
```


<br/><br/><a id="chats"/>

[`@property (nonatomic, readonly, strong) NSDictionary<NSString *, CENChat *> *chats`](#chats)  
A map of all known [Chats](reference-chat) in this instance of ChatEngine.


<br/><br/><a id="chat-global"/>

[`@property (nonatomic, readonly, strong) CENChat *global`](#chat-global)  
A global [Chat](reference-chat) that all [Users](reference-user) join when they connect to ChatEngine. Useful for announcement, alerts, and global events.


<br/><br/><a id="user"/>

[`@property (nonatomic, readonly, strong) CENUserBuilderInterface * (^User)(NSString *uuid)`](#user)  
Property provide access to builder which allow create or fetch [user](reference-user). `create()` API will instantiate new [User](reference-user) instance, or returns an existing instance if user has already been created.  

#### PARAMETERS

Next parameters can be passed to builder:  

| Name    | Type         | Attributes | Description |
|:-------:|:------------:|:----------:| ----------- |  
| `uuid`  | NSString     |            | Unique user identifier. |  
| `state` | NSDictionary | optional   | Dictionary which may contain additional information about \c user and publicly available from ChatEngine network  |  

All `optional` parameters can be omitted from API call (API use builder pattern to provide flexibility).


#### EXAMPLE

```objc
CENConfiguration *configuration = [CENConfiguration configurationWithPublishKey:@"demo-36" subscribeKey:@"demo-36"];
self.client = [CENChatEngine clientWithConfiguration:configuration];
self.client.once(@"$.ready", ^(CENMe *me) {
    CENUser *user = self.client.User(@"PubNub").create();
});
// .....
// Find user instance with 'PubNub' name.
CENUser *user = self.client.User(@"PubNub").get();
```


<br/><br/><a id="users"/>

[`@property (nonatomic, readonly, strong) NSDictionary<NSString *, CENUser *> *users`](#users)  
A map of all known [Users](reference-user) in this instance of ChatEngine.


<br/><br/><a id="me"/>

[`@property (nonatomic, nullable, readonly, strong) CENMe *me`](#me)  
This instance of ChatEngine represented as a special [User](reference-user) known as [Me](reference-me).


<br/><br/><a id="pubnub"/>

[`@property (nonatomic, nullable, readonly, strong) PubNub *pubnub`](#me)  
An instance of PubNub, the networking infrastructure that powers the realtime communication between [Users](reference-user) in Chats.


<br/><br/><a id="isready"/>

[`@property (nonatomic, readonly, getter = isReady, assign) BOOL ready`](#isready)  
Indicates if ChatEngine has fired the `$.ready` event.


### Methods

<a id="constructor"/>

[`+ (instancetype)clientWithConfiguration:(CENConfiguration *)configuration`](#constructor)  
Create and configure new [ChatEngine](reference-chatengine) client instance with pre-defined configuration.  

#### PARAMETERS

| Name    | Type         | Attributes | Description |
|:-------:|:------------:|:----------:| ----------- |  
| `configuration` | [CENConfiguration](reference-configuration) | | Reference on instance which store all user-provided information about how client should operate and handle events. |  

#### EXAMPLE

```objc
CENConfiguration *configuration = [CENConfiguration configurationWithPublishKey:@"demo-36" subscribeKey:@"demo-36"];
self.client = [CENChatEngine clientWithConfiguration:configuration];
```

<br/><br/><a id="connect"/>

[`@property (nonatomic, readonly, strong) CENUserConnectBuilderInterface * (^connect)(NSString *uuid)`](#connect)  
Connect to realtime service and create instance of [Me](reference-me).  

#### PARAMETERS

Next parameters can be passed to builder:  

| Name    | Type         | Attributes | Description |
|:-------:|:------------:|:----------:| ----------- |  
| `uuid`   | NSString | | A unique string for [Me](reference-me). It can be a device id, username, user id, email, etc. Must be alphanumeric. |  
| `state`   | NSDictionary | optional | An object containing information about this client ([Me](reference-me)). This JSON object is sent to all other clients on the network, so no passwords! |  
| `authKey`   | NSString | optional | A authentication secret. Will be sent to authentication backend for validation. This is usually an access token. See [Authentication](concepts-authentication) for more. |  

All `optional` parameters can be omitted from API call (API use builder pattern to provide flexibility).

#### FIRES:

* $.connected

#### EXAMPLE

```objc
CENConfiguration *configuration = [CENConfiguration configurationWithPublishKey:@"demo-36" subscribeKey:@"demo-36"];
self.client = CENChatEngine.Client(configuration);
self.client.connect(@"PubNub").authKey(@"secret").perform();
```


<br/><br/><a id="disconnect"/>

[`@property (nonatomic, readonly, strong) CENChatEngine * (^disconnect)(void)`](#disconnect)  
Disconnect from all [Chats](reference-chat) and mark them as asleep.  

#### EXAMPLE

```objc
// Create a new chat.
CENChat *chat = self.client.Chat().create();

// Disconnect from ChatEngine.
self.client.disconnect();

// Every individual chat will be disconnected.
chat.on(@"$.disconnected", ^{
    // Chat disconnected and asleep.
});

// Changing User
self.client.disconnect();
self.client = CENChatEngine.Client(configuration);
self.client.connect(@"ChatEngine").authKey(@"big-secret").perform();
```