Creating an adapter for Flysystem is pretty straightforward. An adapter must implement the `League\Flysystem\AdapterInterface` which expands upon the `League\Flysystem\ReadInterface`. For some easy fallbacks with streams and visibility defaults you can extend the `League\Flysystem\Adapter\AbstractAdapter`.

```php
<?php

namespace Vendor\Namespace;

use League\Flysystem\Adapter\AbstractAdapter;

class MyAdapter extends AbstractAdapter
{
    // Implement all the method 
}
```

## Return Format

When an Adapter returns any kind of meta data it should ALWAYS return in the format of an array. By doing so, it's possible to get the most out of every API call. Adapters like S3 will return pretty much everything in a single request. With caching enabled, holding back this information will lead to multiple API calls and by doing so impact performance.

## Meta Data Values

key         | description
----------- | ------------------------
type        | file or dir
path        | path to the file or dir
contents    | file contents
stream      | stream resource
visibility  | public or private

## Exception Handling

Exceptions from underlying packages should NOT be caught in case of actual unexpected behaviour. Some adapters will throw a message when a file is not found, which is always possible. This exception will be caught as it is expected behaviour.