Extension is part of plugin package which provide extension to ChatEngine objects functionality.  

Only developer category on this class provide functionality. These methods should be used by plugin developer to provide client with required information about how it should be used.  

### Properties

<a id="configuration"/>

[`@property (nonatomic, nullable, readonly, weak) NSDictionary *configuration`](#configuration)  
Dictionary which is passed during plugin registration and may contain extension configuration information.   

<a id="object"/>

[`@property (nonatomic, nullable, readonly, weak) CENObject *object`](#object)  
Object for which extended interface has been provided.  

<br/><a id="identifier"/>

[`@property (class, nonatomic, readonly, copy) NSString *identifier`](#identifier)  
Unique identifier of plugin which instantiated this extension.  

### Methods

<a id="extensionclassfor"/>

[`- (nullable Class)extensionClassFor:(CENObject *)object`](#extensionclassfor)  
When implemented by plugin, it provide information about [extension](reference-extension) class which should be used for passed `object` instance.  

#### PARAMETERS

| Name    | Type         | Attributes | Description        |
|:-------:|:------------:|:----------:| ------------------ |  
| `object` | [CENObject](reference-object) | | ChatEngine object for which interface extension requested.  |   