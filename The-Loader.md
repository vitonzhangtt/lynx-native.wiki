- [Loader](#loader)
  * [Cache](#cache)
  * [HTMLLoader & ScriptLoader](#htmlloader---scriptloader)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Loader

The loader is responsible for loading html an javascript files from cache or net. 

## Cache
The class `SourceCacheManager` is local cache for source file(html, javascript), which is used in class `GlobalConfigData` of module `config`. The manager contains multiple `SourceCache` instances. 

## HTMLLoader & ScriptLoader
They are subclass of class `LynxLoader`, one for loading HTML and the other for loading javascript. Both are
dependent on class `jscore::Runtime`.  




