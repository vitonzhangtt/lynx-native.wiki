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
