Ekko comes with 3 broadcasters, Pusher, Redis and Logger. You can of course add your own broadcasters, check the [custom broadcasters page](https://github.com/Edwin-Luijten/ekko-bundle/wiki/Custom-broadcasters) on how to.

For a broadcaster to be able to be used, it has to be tagged and implement the `EdwinLuijten\Ekko\Broadcasters\BroadcasterInterface`:
```yaml
tags:
      - { name: "ekko.broadcaster", alias: "logger", default: true }
```
The name key must be `ekko.broadcaster`  
The alias key must be a string, this will be used to configure the container alias.  
The default key is optional, if set it will configure the broadcaster to be accessible as `ekko.broadcaster.default`.
Also you won't have to add it manually as default.

### Pusher

### Prerequisites

``` bash
$ composer require pusher/pusher-php-server
```

### Configuration

```yaml
# your service.yml
services:
  pusher:
    class: Pusher
    arguments:
      - 'app_key'
      - 'app_secret'
      - 'app_id'

  my.pusher_broadcaster:
    class: EdwinLuijten\Ekko\Broadcasters\PusherBroadcaster
    arguments:
      - "@pusher"
    tags:
      - { name: "ekko.broadcaster", alias: "pusher", default: true }

  my.service:
    class: Namespace\Of\MyService
    arguments:
      - "@ekko.broadcaster.default" # or @ekko.broadcaster.pusher
```

### Usage 

```php
// My service class
namespace Namespace\Of\MyService;

use EdwinLuijten\Ekko\Broadcasters\BroadcasterInterface;

class MyService
{
    private $broadcaster;

    public function _construct(BroadcasterInterface $broadcaster)
    {
       $this->broadcaster= $broadcaster;
    }

    public function helloWorld()
    {
        $this->broadcaster->broadcast(['my_channel'], 'my_event', ['message' => 'hello-world']);
    }
}
```

### Redis

### Prerequisites

``` bash
$ composer require predis/predis
```

### Configuration

```yaml
# your service.yml
services:
  redis:
    class: Predis\Client
    
  my.redis_broadcaster:
    class: EdwinLuijten\Ekko\Broadcasters\RedisBroadcaster
    arguments:
      - "@redis"
    tags:
      - { name: "ekko.broadcaster", alias: "redis", default: true }

  my.service:
    class: Namespace\Of\MyService
    arguments:
      - "@ekko.broadcaster.default" # or @ekko.broadcaster.redis
```

### Usage 

```php
// My service class
namespace Namespace\Of\MyService;

use EdwinLuijten\Ekko\Broadcasters\BroadcasterInterface;

class MyService
{
    private $broadcaster;

    public function _construct(BroadcasterInterface $broadcaster)
    {
       $this->broadcaster= $broadcaster;
    }

    public function helloWorld()
    {
        $this->broadcaster->broadcast(['my_channel'], 'my_event', ['message' => 'hello-world']);
    }
}
```

### Logger

### Prerequisites

Monolog should already be included in symfony but in case you don't have it:

``` bash
$ composer require monolog/monolog
```

### Configuration

```yaml
# your service.yml    
  my.logger_broadcaster:
    class: EdwinLuijten\Ekko\Broadcasters\LoggerBroadcaster
    arguments:
      - "@monolog.logger"
    tags:
      - { name: "ekko.broadcaster", alias: "logger", default: true }

  my.service:
    class: Namespace\Of\MyService
    arguments:
      - "@ekko.broadcaster.default" # or @ekko.broadcaster.logger
```

### Usage 

```php
// My service class
namespace Namespace\Of\MyService;

use EdwinLuijten\Ekko\Broadcasters\BroadcasterInterface;

class MyService
{
    private $broadcaster;

    public function _construct(BroadcasterInterface $broadcaster)
    {
       $this->broadcaster= $broadcaster;
    }

    public function helloWorld()
    {
        $this->broadcaster->broadcast(['my_channel'], 'my_event', ['message' => 'hello-world']);
    }
}
```