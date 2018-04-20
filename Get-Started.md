### Get Code

[ChatEngine](https://github.com/pubnub/chat-engine) can be integrated into your project using [CocoaPods](https://cocoapods.org). Next two steps will help prepare environment and project for [ChatEngine](https://github.com/pubnub/chat-engine) usage: 
1. Latest version of [CocoaPods](https://cocoapods.org) required. Following commands can be used to install and/or update [CocoaPods](https://cocoapods.org):  
    ```shell
    gem install cocoapods
    gem update cocoapods
    ```

2. Create or update existing [Podfile](https://guides.cocoapods.org/syntax/podfile.html) in your project root folder and add:
    ```ruby
    pod 'CENChatEngine'
    ```

### PubNub ChatEngine

PubNub ChatEngine is an object oriented event emitter based framework for building chat applications in Objective-C. It reduces the time to build chat applications drastically and provides essential components like typing indicators, online presence monitoring and message history out of the box.

The real time server component is provided by PubNub. ChatEngine is designed to be extensible and includes a plugin framework to make adding new features simple.

PubNub ChatEngine is an object oriented event emitter based framework for building chat applications in Objective-C. PubNub ChatEngine makes it easy to build Slack, Flowdock, Discord, Skype, Snapchat, or WhatsApp with ease.

The real time server component is provided by PubNub. PubNub ChatEngine is extensible and includes a plugin framework to make dropping in features simple.  

Include ChatEngine
```objc
#import <CENChatEngine/ChatEngine.h>
```

### Automagic PubNub Setup

[![automated-chatengine-setup](https://user-images.githubusercontent.com/794617/39043196-6a8f92a0-4495-11e8-957a-a3347878dc72.png)](https://chat-engine-setup.pubnub.com)