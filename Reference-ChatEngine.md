### Subclass  

* [Emitter](reference-emitter)  

### Methods

<a id="constructor"/>

`+ (instancetype)clientWithConfiguration:(CENConfiguration *)configuration`  
Create and configure new [ChatEngine](reference-chatengine) client instance with pre-defined configuration.  

#### EXAMPLE

```objc
CENConfiguration *configuration = [CENConfiguration configurationWithPublishKey:@"demo-36" subscribeKey:@"demo-36"];
self.client = [CENChatEngine clientWithConfiguration:configuration];
```

#### PARAMETERS

| Name      | Type     | Description |
| --------- | -------- | ----------- |
| `configuration`   | CENConfiguration | Reference on instance which store all user-provided information about how client should operate and handle events. |  