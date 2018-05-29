# CENMarkdownPlugin

This plugin provide ability to pre-process received messages which contain [Markdown](https://daringfireball.net/projects/markdown/syntax) markup language elements to [NSAttributedString](https://developer.apple.com/documentation/foundation/nsattributedstring?language=objc) which can be UI components which is able to present attributed string.  

To make it easier to integrate into projects, plugin contains simplified [Markdown](https://daringfireball.net/projects/markdown/) parser which allow to send messages with following markup elements: _italic_, **bold**, `code`, [links](https://pubnub.com) and images.  
More advanced [Markdown](https://daringfireball.net/projects/markdown/) processors should be added as dependencies and add another `library.framework` which can be problem if [ChatEngine](reference-chatengine) is bundled inside of another library.

### Configuration

Markdown plugin allow to customize fonts which should be used to known traits and keys from which data should be pulled out from message payload.  

Configuration dictionary root may contain data under keys specified in `CENMarkdownConfiguration` typedef described [here](reference-markdown-configuration).
