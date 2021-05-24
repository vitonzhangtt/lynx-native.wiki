# Layout & Render 

The `render` module use the `lepus VM` to calculate coordinator of `Node`.
The `layout` module is responsible for layout the `Node`.

## Layout module

The class `Node` define as parent class of all element.

The class `ContainerNode` is a container for child node, it has a parent node and multiple child node.

The class `LayoutObject` is related to layout.

The class `CSSStaticLayout` is the layout engine, it is complex and dependent on class `LayoutObject`.

### Node class inherit 
```
Node
| 
|-- ContainerNode
      |
      |-- LayoutObject 
            |
            |-- RenderObject
```

### Layout 

The class `CSSStaticLayout` is the layout engine which is used in class `LayoutObject` and subclass of `LayoutObject`.


## Render

### RenderObject

The inherit relationship of class `RenderObject`:

```
LayoutObject       EventTarget
|                      |
|----------------------|       
           |     
      RenderObject
           |
           |-- VieW 
           |     |-- Body, CellView, ListShadow, ScrollView, SwiperView, ViewStub
           |
           |-- TextNode
           |-- Span
           |-- ListView
           |-- Label
           |     |-- RichText
           |
           |-- Input
           |     |-- TextArea
           |
           |-- ImageView
           |-- ExtendedView
                    |-- CanvasView   
```
In file `render_object_type.h`, there are the type of render objects.

### RenderTreeHost

The class `RenderTreeHost` is as the host of RenderObject objects tree. It is dependent on `jscore::JSContext`, `jscore::ThreadManager`, `RenderObject`, `RenderCommandCollector`, `RenderTreeHostImpl`. This source of this class
maybe in non-stable status <sup>[1]</sup>. 
 

The class `RenderTreeHost` is the **entry** of this module and used by the **Runtime module**, as the following:
```cpp
class Runtime : public base::RefCountPtr<Runtime>{
// ... 
 protected:
    base::ScopedPtr<ThreadManager> thread_manager_;
    base::ScopedRefPtr<lynx::RenderTreeHost> render_tree_host_;
};
```

| Component | Description |
| --- | --- |
| class RenderTreeHostImpl, RenderTreeHostImplIOS | Rendering the render object and calling specific platform implementation. |
| class RenderCommand | The type abstract the render command. |
| class RenderObject | The type abstract a renderable object, it also can be as the event target. It's dependent on class `RenderObjectImpl` and class `RenderTreeHost`. `RenderObject` sends variable commands to `RenderTreeHost` and creates variable commands using `RenderObjectImpl`. |
| class RenderObjectImpl | Define the interfaces that is be implemented by specific platform, e.g. class ` RenderTreeHostImplIOS`. This type has a weak reference to `RenderObject` object. |
| class RenderObjectImplIOS | The implantation of `RenderObjectImpl` for iOS platform. |

#### Render Commands
The render commands contains the following:
```
RenderCommand
   |-- RendererOperatorCommand
   |-- RendererPosUpdateCommand 
   |-- RendererSizeUpdateCommand
   |-- RendererStyleUpdateCommand
   |-- RendererAttrUpdateCommand
   |-- RendererEventUpdateCommand
   |-- RendererDataUpdateCommand
   |-- RendererAnimateCommand
   |-- RendererCancelAnimationCommand
```

The class `RenderCommandCollector` is as the collector of render commands, also it's as a queue of render commands.
In the `main` branch, this class is unused as the following code snippet:
```cpp
// render_tree_host.cc
void RenderTreeHost::UpdateRenderObject(RenderCommand* command) {
  // exec command immediately
  thread_manager_->RunOnUIThread(command);

  // collect command and wait vsync signal to exec
  // collector_.Collect(command);
}
```

#### Render State Machine

The render state contains the following:

```cpp
// render_tree_host_impl.h
    enum RenderState {
        RENDER_STATE_NONE,
        RENDER_STATE_BEGIN_FRAME,
        RENDER_STATE_BEGIN_FRAME_COMPLETE,
        RENDER_STATE_COMMIT,
        RENDER_STATE_COMMIT_COMPLETE,
        RENDER_STATE_COMPLETE,
    };
```
 
#### Render object factory
class `RenderFactory` is the factory which create RenderObject from `tag`. The tags are listed in `render_factory.h` file.




### Event Target
The class `EventTarget` is as the target of event. It wrap a `jscore::LynxObject` instance which is real target of event. The event is a string, each event could have multiple listener. The listener is an object of class `EventListener`. Event target and listener are dependent on `jscore` module.



