### Broadcast Manager

The broadcast manager is available as a service `ekko.broadcast.manager`.

```yaml
# your service.yml
services:
  my.service:
    class: Namespace\Of\MyService
    arguments:
      - "@ekko.broadcast.manager"
```

```php
// My service class
namespace Namespace\Of\MyService;

use EdwinLuijten\Ekko\BroadcastManager;

class MyService
{
    public function _construct(BroadcastManager $broadcastManager)
    {
       $this->broadcasteManager = $broadcastManager;
    }

    public function helloWorld()
    {
        $this->broadcastManager->broadcast(['my_channel'], 'my_event', ['message' => 'hello-world']);
    }
}
```

### Configure a broadcaster
