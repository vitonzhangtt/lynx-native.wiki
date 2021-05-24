
# Runtime

This is core module.

## ThreadManager

The class `ThreadManager` manages two thread: Javascript Thread and UI Thread and is as wrapper of these threads.
Also, the manager dispatches task to different thread by `base::Closure` instance.

### Message Loop

## LynxObject

The subclass of class `LynxObject` is as following:
| Component | Description |
| --- | --- |
| class Animation | cell |
| class Canvas2DContext | cell |
| class Console | cell |
| class Document | cell |
| class Element | cell |
| class Global | cell |
| class Loader | cell |
| class LynxObjectPlatform | cell |
| class Navigator | cell |
| class PluginClient | cell |
| class Screen | cell |

## JS

### ObjectWrap
As a wrapper of `LynxObject` instance. class `ObjectWrap` is dependent on class `jscore::JSContext` and class `jscore::LynxObject`. `ObjectWrap` instance is as an observer of the `JSContext` instance.

### JSVM
The instance of class `JSVM` is for executing the JavaScript on specific platform.

### JSContext 
The class `JSContext` is dependent on `Runtime`, `JSVM`, `UserAgent`, `ClassTemplateStorage`, `Global`, `base::ObserverList`. The subclass of `JSContext` is class `JSCContext`(JSC: JavaScriptCore) on iOS platform.

### ClassTemplate & ClassTemplateStorage

The class `ClassTemplate` instance is the template for 


## JSC
The `JSC` is platform-related implementations. We are focus on iOS platform.
 


 

## runtime


 