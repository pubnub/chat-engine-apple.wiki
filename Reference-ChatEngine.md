### Subclass  

* [Emitter](reference-emitter)  

### Methods

<a id="constructor"/>

[`+ (instancetype)clientWithConfiguration:(CENConfiguration *)configuration`](#constructor)  
Create and configure new [ChatEngine](reference-chatengine) client instance with pre-defined configuration.  

#### EXAMPLE

```objc
CENConfiguration *configuration = [CENConfiguration configurationWithPublishKey:@"demo-36" subscribeKey:@"demo-36"];
self.client = [CENChatEngine clientWithConfiguration:configuration];
```

#### PARAMETERS

| Name      | Type     | Description |
| --------- | -------- | ----------- |
| `configuration`   | [CENConfiguration](reference-configuration) | Reference on instance which store all user-provided information about how client should operate and handle events. |  


<br/><br/><a id="chat"/>

[`- (CENChat *)Chat().name(NSString *).private(BOOL).autoConnect(BOOL)
         .meta(NSDictionary *).group(NSString *).create()`](#chat)  
[`- (CENChat *)Chat().name(NSString *).private(BOOL).get()`](#chat)  
Creates a new [Chat](reference-chat) instance, or returns an existing instance if chat has already been created.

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

#### PARAMETERS

| Name          | Type         | Attributes | Description |
| ------------- | ------------ | ---------- | ----------- |
| `name `       | NSString     | optional   | Chat name.<br/>**Default:** Random unixtimestamp-based name.  |  
| `private`     | BOOL         | optional   | Whether chat require owner's authorization to get access to it or not.<br/>Public chat(s) can be accessed by any user, but `private` require it's owner to grant access rights to read and write.<br/>**Default:** `NO` |  
| `autoConnect` | BOOL         | optional   | Whether chat should start receive updates on creation or not.<br/>If set to `YES`, [ChatEngine](reference-chatengine) will subscribe for real-time updates after chat instance will be created.<br/>**Default:** `YES` |  
| `meta `       | NSDictionary | optional   | Reference on meta data which should be appended to created [chat](reference-chat).<br/>This option require to set
`enableMeta` to `YES` in [CENConfiguration](reference-configuration) which used for [ChatEngine](reference-chatengine) configuration.  |  
| `group `       | NSString     | optional   | Chat(s) aggregation group name. Available values descrived by [CENChatGroup](reference-structure-chat-groups) structure<br/>**Default:** `custom`.  |  

All `optional` parameters can be omitted from API call (API use builder pattern to provide flexibility).