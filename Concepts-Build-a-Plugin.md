Check out [markdown](plugins-markdown) and [typing indicator](plugins-typing-indicator) plugins for some examples of plugins.  

#### WHAT IS A PLUGIN?  

A plugin is set of classes which allow to augment ChatEngine objects functionality and data flow within.  

### Plugin Anatomy

Plugin package consist from two or three components (depending from plugin requirements): [plugin](reference-plugin), [extension](reference-extension) and [middleware](reference-middleware).  
The plugin entry point is subclass of [Plugin](reference-plugin). Each plugin class has set of methods which allow plugin system to retrieve information about extensions and middleware which should be bound to specific object.   

### Extensions

Objective-C allow to extend class interfaces only at run-time - so it is impossible to extend it before app run with plugins. As way to solve it, added helper method to objects which can be used with plugins:  
```objc
chat.extension(@"myPlugin", ^(id extension) {
    // 'id' can be replaced with actual plugin's extension class name.
});
```  

Extension and it's data bound to `chat` will be available only within this block. If access to extension required later, reference on used object (`chat` in this case) should be passed to async operation completion block. When async operation will require access to object data and extension []