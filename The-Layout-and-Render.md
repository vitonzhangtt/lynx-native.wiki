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
 

The class `RenderTreeHost` is the entry of this module and used by the Runtime module, as the following:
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


#### Render Command


