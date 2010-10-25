**getCache** is a general purpose Snippet for MODx Revolution that can cache output from another MODx Element for a configurable amount of time, and utilizing a configurable cache handler.

Note that **getCache** uses the cache handler configured for [[cache_resource|http://rtfm.modx.com/display/revolution20/cache_resource]] and caches using a key based on the Resource's cache key it is running on, so that when a Resource cache is cleared, so will the cached output of the Element being called by getCache.

* [[Properties]]