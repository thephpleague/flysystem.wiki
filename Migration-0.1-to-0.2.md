The version bump to 0.2 moved the package into a new namespace. The base namespace was moved from `Flysystem` to `League\Flysystem`. To easy the transition for existing applications, use [Poser](http://github.com/FrenkyNet/Poser):

```php
<?php

use Poser\Poser;

Poser::alias(array(
    'Flysystem\\*' => 'League\\Flysystem\\$1',
));

Poser::register();
```

And you're good to go! You can now change the namespaces at your own pace, without breaking your app.