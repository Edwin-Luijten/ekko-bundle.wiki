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
        // Set a default broadcaster
        $this->broadcastManager->setDefaultBroadcaster(new SomeBroadcaster(new Client()));

        // Add a broadcaster
        $this->broadcastManager->add('my-broadcaster', new SomeBroadcaster(new Client()));

        // Calls broadcast on the default broadcaster
        $this->broadcastManager->broadcast(['my_channel'], 'my_event', ['message' => 'hello-world']);

        // Calls broadcast on a specific broadcaster
        $this->broadcastManager->connection('my-broadcaster')->broadcast(['my_channel'], 'my_event', ['message' => 'hello-world']);
    }
}
```

### Configure a broadcaster
