The [ChatEngine](reference-chatengine) object is `CENEventEmitter` subclass. Configures an event emitter that other [ChatEngine](reference-chatengine) objects inherit. Adds shortcut methods for `self.on()`, `self.emit()`, etc.

### METHODS

<a id="off"/>

[`off(NSString *event, id handler)`](#off)  

Stop a handler block from listening to an event.  

#### EXAMPLE

```objc
self.eventHandlingBlock = ^(NSDictionary *payload) {
    NSLog(@"Something happened!");
};

object.on(@"event", self.eventHandlingBlock);
// .....
object.off(@"event", self.eventHandlingBlock);
```

#### PARAMETERS

| Name      | Type     | Description |
| --------- | -------- | ----------- |
| `event`   | NSString | The event name. |
| `handler` | id       | Reference on same handler block which has been used with `on()` or `onAny`. |  


<p id="on">[`on(NSString *event, id handler)`](#on)</p>  
Listen for a specific event and fire a handler block when it's emitted. Supports wildcard matching.  

#### EXAMPLE

```objc
// Get notified of 'event'.
object.on(@"event", ^(NSDictionary *payload) {
    NSLog(@"'event' was fired");
});

/**
 * If handler block added to listen events from ChatEngine instance
 * itself, it should prepend parameter which represent object 
 * which sent 'event'.
 */
self.client.on(@"event", ^(id emitter, NSDictionary *payload) {
    NSLog(@"'event' was fired", event);
});

/**
 * Get notified of event.a and event.b.
 * Handler block include additional argument to which handled event 
 *  name will be passed. 
 */
object.on(@"event.*", ^(NSString *event, NSDictionary *payload) {
    NSLog(@"'%@' was fired", event);
});

/**
 * If handler block added to listen events from ChatEngine instance
 * itself, it should add second parameter which represent object 
 * which sent 'event.a' or 'event.b'.
 */
self.client.on(@"event.*", ^(NSString *event, id emitter, NSDictionary *payload) {
    NSLog(@"'%@' was fired", event);
});
```

#### PARAMETERS

| Name      | Type     | Description |
| --------- | -------- | ----------- |
| `event`   | NSString | The event name. |
| `handler` | id       | The handler block to run when the event is emitted. |  


<p id="onAny">[`onAny(void(^)(NSString *event, NSDictionary *payload))`](#onany)</p>  
Listen for any event on this object and fire a handler block when it's emitted.  

#### EXAMPLE

```objc
object.onAny(^(NSString *event, NSDictionary *payload) {
    NSLog(@"All events trigger this.");
});

/**
 * If handler block added to listen events from ChatEngine instance
 * itself, it should add second parameter which represent object 
 * which sent event.
 */
self.client.onAny(^(NSString *event, id emitter, NSDictionary *payload) {
    NSLog(@"All events trigger this.");
});
```

#### PARAMETERS

| Name      | Type     | Description |
| --------- | -------- | ----------- |
| `handler` | id       | The handler block to run when any event is emitted. First parameter. |  


<p id="once">[`once(NSString *event, id handler)`](#once)</p>  
Listen for an event and only fire the handler block a single time.  

#### EXAMPLE

```objc
object.once(@"message", ^(NSDictionary *payload) {
    NSLog(@"This is only fired once!");
});

/**
 * If handler block added to listen events from ChatEngine instance
 * itself, it should prepend parameter which represent object 
 * which sent event.
 */
self.client.once(@"message", ^(id emitter, NSDictionary *payload) {
    NSLog(@"This is only fired once!");
});
```

#### PARAMETERS

| Name      | Type     | Description |
| --------- | -------- | ----------- |
| `event`   | NSString | The event name. |
| `handler` | id       | The handler block to run once. |  