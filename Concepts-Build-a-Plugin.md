Check out [markdown](plugins-markdown) and [typing indicator](plugins-typing-indicator) plugins for some examples of plugins.  

### What is Plugin?  

A plugin is set of classes which allow to augment ChatEngine objects functionality and data flow within.  

### Plugin Anatomy

Plugin package consist from two or three components (depending from plugin requirements): [plugin](reference-plugin), [extension](reference-extension) and [middleware](reference-middleware).  
The plugin system use subclass of [Plugin](reference-plugin) as entry point. This class using developer-available interface provide information which is required by plugin system to identify where and how plugin's package components should be used.  


### Plugin

After you create class which will be entry point, import corresponding header and use it as super class:  
```objc
#import <CENChatEngine/CEPPlugin.h>

@interface MyPlugin : CEPPlugin

@end
```

In your _MyPlugin_ implementation file import developer's category for plugin:  

```objc
#import <CENChatEngine/CEPPlugin+Developer.h>
```

Available methods from developer interface described [here](reference-plugin).

### Extensions

Objective-C allow to extend class interfaces only at run-time - so it is impossible to extend it before app run with plugins. As way to solve it, added helper method to objects which can be used with plugins:  
```objc
chat.extension(@"myPlugin", ^(id extension) {
    // 'id' can be replaced with actual plugin's extension class name.
});
```  

Extension and it's data bound to `chat` will be available only within this block. If access to extension required later, reference on used object (`chat` in this case) should be passed to async operation completion block. When async operation will require access to object data and extension []