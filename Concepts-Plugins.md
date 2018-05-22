### Adding Plugins

It's super easy to use plugins. Just import plugin as any other framework into your classes which use [ChatEngine](reference-chatengine).

ChatEngine provided plugins can be added through CocoaPods by adding corresponding _pod_ line into **Podfile**. In this example we will use [Unread messages count](plugins-unread-messages-count) plugin as reference. First, add it into **Podfile**:  
```ruby
pod "CENChatEngine/Plugin/UnreadMessages"
```

Next we need to integrate it into project by running following command:
```
pod install
```  

Now we can import plugin into class which is responsible for work with [ChatEngine](reference-chatengine) client:
```objc
// Import plugin.
#import <CENChatEngine/CENUnreadMessagesPlugin.h>
```

### Registration

Plugin should be registered with required [ChatEngine](reference-chatengine) client so it can be used.  
There is two ways to register plugin: [proto](#register-proto-section) and [object plugin](#register-object-plugin-section).  

All plugin middleware will be called in same order as their plugins have been registered with [ChatEngine](reference-chatengine).  

Plugins can be registered by their default identifier (which is set by developer) or using custom user-provided values.  
Custom identifiers may became helpful, when same plugin should be used on object with different configurations. Also different identifiers can be useful for plugin developers when their plugin depends on another's plugin extensions (custom identifier here will help to avoid collusion with plugins which may be used by another plugins or user on their own).   

<a id="register-proto-section"/>  

##### PROTO

Proto plugins registered for specific object type ([Chat](reference-chat), [User](reference-user), [Me](reference-me) or [Search](reference-search)) and allow [ChatEngine](reference-chatengine) client plugins system to bind specified plugin to each new instance of specified object type.  

<a id="register-proto"/>  

[`@property (nonatomic, readonly, strong) CENPluginsBuilderInterface * (^proto)(NSString *object, Class plugin)`](#register-proto)
Property provide access to builder which allow create or fetch [chat](reference-chat). `create()` API will instantiate new [Chat](reference-chat) instance, or returns an existing instance if chat has already been created.  

###### PARAMETERS

Next parameters can be passed to builder:  

| Name            | Type         | Attributes | Default                            | Description |
|:---------------:|:------------:|:----------:|:----------------------------------:| ----------- |
| `object`        | NSString     | | | Name of one of available [ChatEngine](reference-chatengine) objects: [Chat](reference-chat), [User](reference-user), [Me](reference-me) or [Search](reference-search) |  
| `plugin`        | Class        | | | Reference on class of plugin which should be registered. Plugin class should be subclass of [plugin](reference-plugin). |  
| `identifier`    | NSString     | optional | | Custom identifier under which initialized plugin will be stored and can be retrieved. |  
| `configuration` | NSDictionary | optional | | Reference on dictionary with plugin configuration (if required by plugin). |  

All `optional` parameters can be omitted from API call (API use builder pattern to provide flexibility).   

###### EXAMPLE

```objc
self.client.proto(@"Chat", [CENUnreadMessagesPlugin class]).store();
```

<a id="register-object-plugin-section"/>

##### OBJECT


Register plugin to work with specific object. Following object has interface which allow to register plugins: [Chat](reference-chat), [User](reference-user), [Me](reference-me) and [Search](reference-search).  

<a id="register-object-plugin"/>

[`@property (nonatomic, readonly, strong) CENPluginsBuilderInterface * (^proto)(NSString *object, Class plugin)`](#register-object-plugin)
Property provide access to builder which allow create or fetch [chat](reference-chat). `create()` API will instantiate new [Chat](reference-chat) instance, or returns an existing instance if chat has already been created.  

###### PARAMETERS

Next parameters can be passed to builder:  

| Name            | Type         | Attributes | Default                            | Description |
|:---------------:|:------------:|:----------:|:----------------------------------:| ----------- |
| `object`        | NSString     | | | Name of one of available [ChatEngine](reference-chatengine) objects: [Chat](reference-chat), [User](reference-user), [Me](reference-me) or [Search](reference-search) |  
| `plugin`        | Class        | | | Reference on class of plugin which should be registered. Plugin class should be subclass of [plugin](reference-plugin). |  
| `identifier`    | NSString     | optional | | Custom identifier under which initialized plugin will be stored and can be retrieved. |  
| `configuration` | NSDictionary | optional | | Reference on dictionary with plugin configuration (if required by plugin). |  

All `optional` parameters can be omitted from API call (API use builder pattern to provide flexibility).   

###### EXAMPLE

```objc
self.client.proto(@"Chat", [CENUnreadMessagesPlugin class]).store();
```

#### REGISTRATION
Plugin should be registered with specific object:
```objc
// Create a new chatroom.
CENChat *someChatroom = self.client.Chat().name(@"new-channel").create();

// Attach the plugin to the new chatroom.
someChatroom.plugin([CENMarkdownPlugin class]).store();
```

or registered as proto plugin for specific objects type using [ChatEngine](reference-chatengine) client:  
```objc
/**
 * Add typing indicator plugin functionality to each chat instance which will be 
 * created during ChatEngine client lifecycle.
 */
self.client.proto(@"Chat", [CENTypingIndicatorPlugin class]).store()
```  

Proto plugins can be registered for: [Chat](reference-chat), [User](reference-user), [Me](reference-me) and [Search](reference-search).  

#### PLUGIN IDENTIFIER

By default, plugins use identifier, which has been defined by their developer. This is good way to handle it in most cases.
Sometimes it is required to have few plugins of same type and different configurations should be used. To make it possible, plugins can be registered with different identifiers:  
```objc
CENChat *someChatroom = self.client.Chat().name(@"new-channel").create();
someChatroom.plugin([CENTypingIndicatorPlugin class]).identifier(@"ti1").configuration(@{ ... }).store();
someChatroom.plugin([CENTypingIndicatorPlugin class]).identifier(@"ti2").configuration(@{ ... }).store();

// Get reference on typing indicator plugin chat extension.
someChatroom.extension(@"ti2", ^(CENTypingIndicatorExtension *extension) {
    // Work with extension.
});
```  

Plugin developers may add helper methods, which allow easier manipulate with extension and middleware using static functions.

#### CHECK EXISTS

It is possible to check whether plugin already registered for object using it's class or identifier which has been used during registration:  
```objc
if (someChatroom.plugin(@"ti2").exists()) {
    // Plugin with 'ti2' identifier already registered.
}
```

Same check can be done for proto plugin and specification of object type:  
```objc
if (self.client.proto(@"Chat", @"ti2").exists()) {
    /** 
     * Proto plugin with 'ti2' identifier already registered for all 
     * Chat instances.
     */
}
```

#### PLUGIN REMOVAL

It is possible to remove plugin using it's class or identifier which has been used during registration:  
```objc
someChatroom.plugin([CENTypingIndicatorPlugin class]).remove()
```  

Proto plugins removed in a same way with specification of object type:  
```objc
self.client.proto(@"Chat", [CENTypingIndicatorPlugin class]).remove();
```