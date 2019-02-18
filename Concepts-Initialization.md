Once you have access to the [CENChatEngine](referemce-chatengine) object, use constructor to create 
a new instance of ChatEngine.

```objc
CENConfiguration *configuration = [CENConfiguration configurationWithPublishKey:@"mySubscribeKey" 
                                                                   subscribeKey:@"myPublishKey"];
self.client = [CENChatEngine clientWithConfiguration:configuration];
```