- [Parser](#parser)
  * [RenderParser](#renderparser)
  * [Tag Type](#tag-type)
  * [Components](#components)

# Parser


## RenderParser

The class `RenderParser` is the interface of this module. `RenderParser` is used in the `Runtime` module:
```cpp
    void Runtime::LoadHTML(const std::string& html) {
        if (html.empty())
            return;
        render_tree_host()->host_impl()->SetParseStart();
        parser::RenderParser parser(render_tree_host(), this);
        parser.Insert(html);
        thread_manager_->RunOnJSThread(
            base::Bind(&lynx::RenderTreeHost::TreeSync, render_tree_host_)); 
        render_tree_host()->ForceFlushCommands();
        render_tree_host()->host_impl()->SetParseFinished();
    }
```

The `RenderParser` is dependent on `lynx::RenderTreeHost` and `jscore::Runtime`, and use the following components.

## Tag Type
The tags that are supported in this module is defined in file `lynx_names.h`.

## Components
| Component | Description |
| --- | --- |
| class `RenderStyle`, struct `Style` | `Style` abstracts the style which has a key and value. The `RenderStyle` as the container and generator of `Style` instance. |
| class `StyleParser` | Parsing style and apple the style for `lynx::RenderObject` instance. |
| class `RenderToken` | Represent a tag, e.g.: `<area/>`. See [Tag Type](#tag-type) |
| class `RenderTokenizer` | Scan the string and parse the string into RenderToken object. |
| class `TreeBuilder` | Using the `RenderToken` instance to build the DOM Tree. |
| class `InputStream` | Abstract a Stream from string, as the input of `RenderTokenizer`. |
