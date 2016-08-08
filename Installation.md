## Via Composer

``` bash
$ composer require edwin-luijten/ekko-bundle
```

## Enable the bundle

Enable the bundle by adding it to the list of registered bundles
in the `app/AppKernel.php` file of your project:

```php
<?php
// app/AppKernel.php

// ...
class AppKernel extends Kernel
{
    public function registerBundles()
    {
        $bundles = array(
            // ...

            new EdwinLuijten\EkkoBundle\EkkoBundle(),
        );

        // ...
    }

    // ...
}
```

Ekko comes with 3 broadcasters, Pusher, Redis and Logger. Check the [broadcasters page](https://github.com/Edwin-Luijten/ekko-bundle/wiki/Broadcasters) on how to use them.