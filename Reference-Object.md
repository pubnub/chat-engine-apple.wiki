Base class for all [ChatEngine](reference-chatengine) objects which provide support for [plugins](concepts-plugins) and forward events to [ChatEngine](reference-chatengine).

### Subclass  

* [Emitter](reference-emitter)  

### Methods

<a id="off"/>

`off(NSString *event, id handler)`  
Inherited from: [Emitter.off](reference-emitter#off)  
Stop a handler block from listening to an event.  

<br/><a id="on"/>

`on(NSString *event, id handler)`  
Inherited from: [Emitter.on](reference-emitter#on)  
Listen for a specific event and fire a handler block when it's emitted. Supports wildcard matching.  

<br/><a id="onany"/>

`onAny(void(^)(NSString *event, NSDictionary *payload))`  
Inherited from: [Emitter.onAny](reference-emitter#onany)  
Listen for any event on this object and fire a handler block when it's emitted.  

<br/><a id="once"/>

`once(NSString *event, id handler)`  
Inherited from: [Emitter.once](reference-emitter#once)  
Listen for an event and only fire the handler block a single time.  
 
<br/><a id="plugin"/>

`plugin(id plugin)`  
Tutorials: [Plugins](concepts-plugins)  
Binds a plugin to this object.  

#### PARAMETERS

| Name      | Type     | Description |
| --------- | -------- | ----------- |
| `plugin ` | id       | The plugin class or identifier. |