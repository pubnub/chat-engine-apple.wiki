# CENMarkdownPlugin

This plugin provide ability to pre-process received messages which contain [Markdown](https://daringfireball.net/projects/markdown/syntax) markup language elements to [NSAttributedString](https://developer.apple.com/documentation/foundation/nsattributedstring?language=objc) which can be UI components which is able to present attributed string.  

To make it easier to integrate into projects, plugin contains simplified [Markdown](https://daringfireball.net/projects/markdown/) parser which allow to send messages with following markup elements: _italic_, **bold**, `code`, [links](https://pubnub.com) and images.  
More advanced [Markdown](https://daringfireball.net/projects/markdown/) processors should be added as dependencies and add another `<library>.framework` which can be problem if [ChatEngine](reference-chatengine) is bundled inside of another library.

### Integration

To integrate markdown plugin with you project, it should be added into **Podfile**:  
```ruby
pod 'CENChatEngine/Plugin/Markdown'
```

Next we need to integrate it into project by running following command:
```
pod install
```  

Now we can import plugin into class which is responsible for work with [ChatEngine](reference-chatengine) client:
```objc
// Import plugin.
#import <CENChatEngine/CENMarkdownPlugin.h>
```

### Configuration

Markdown plugin allow to customize fonts which should be used to known traits and keys from which data should be pulled out from message payload.  

Configuration dictionary root may contain data under keys specified in `CENMarkdownConfiguration` typedef described [here](reference-markdown-configuration).


### Register plugin

Plugin can be registered for specific [Chat](reference-chat) instance or for all [Chat](reference-chat) instances created by client (as proto plugin). More about plugins registration explained [here](concepts-plugins).  

In example we will register markdown plugin for [global](reference-chatengine#global) chat for simplicity with some non-default [configuration](#configuration)