### Using Plugins

It's super easy to use plugins. Just import plugin as any other framework into your classes which use [ChatEngine](reference-chatengine):  
```objc
// Import plugin.
#import <CENChatEngine/CENMarkdownPlugin.h>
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
[someChatroom extensionWithIdentifier:@"ti2"
                              context:^(CENTypingIndicatorExtension *extension) {
    // Work with extension.
}];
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