Lets create a broadcaster for [Firebase](https://firebase.google.com/).
In this example we will utelize the realtime database: [https://firebase.google.com/docs/database/](https://firebase.google.com/docs/database/)

1. Start by creating a project in firebase.
2. Add the firebase library for php
3. Create the broadcaster class
4. Configure the broadcaster
5. Use the broadcaster

## Create a project in firebase

Go to the [firebase console](https://console.firebase.google.com/) and create a new project.

## Add the firebase library

``` bash
$ composer require require ktamas77/firebase-php
```

## Create the broadcaster class

Create a new class eg.: `FirebaseBroadcaster`

```php
<?php

namespace MyBroadcaster;

use EdwinLuijten\Ekko\Broadcasters\BroadcasterInterface;
use Firebase\FirebaseInterface;

class FirebaseBroadcaster implements BroadcasterInterface
{

    private $firebase;

    public function __construct(FirebaseInterface $firebase)
    {
        $this->firebase = $firebase;
    }

    /**
     * Broadcast the given event.
     *
     * @param  array $channels
     * @param  string $event
     * @param  array $payload
     * @return void
     */
    public function broadcast(array $channels, $event, array $payload = [])
    {
        $this->firebase->set(reset($channels), $payload);
    }

    public function getClient()
    {
        return $this->firebase;
    }

    public function __call($method, $arguments)
    {
        return call_user_func_array([$this->firebase, $method], $arguments);
    }
}
```

## Configuration
In your firebase console click on the settings icon (next to your project name on the left). Then click on general and remember your project id.

The url of your database will be `https://{ your-project-id }.firebaseio.com`
Use your database url as first parameter, copy the secret key of your database and use that one as the second parameter.

```yaml
# your service.yml
services:
  firebase:
    class: Firebase\FirebaseLib
    arguments:
      - "your-database-url"
      - "your-database-secret"

  firebase.broadcaster:
    class: FrontEndBundle\Broadcasters\FirebaseBroadcaster
    arguments:
      - "@firebase"
    tags:
      - { name: "ekko.broadcaster", alias: "firebase", default: true }

  my.service:
    class: Namespace\Of\MyService
    arguments:
      - "@ekko.broadcaster.default" # or @ekko.broadcaster.firebase
```

## Usage

### PHP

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
        $this->broadcaster->broadcast(['posts'], 'my_event', ['message' => 'hello-world']);
    }
}
```

### Javascript

```javascript
<script src="https://www.gstatic.com/firebasejs/3.2.1/firebase.js"></script>
<script>
    // Initialize Firebase
    var config = {
        apiKey: "{ your-api-key }",
        authDomain: "{ your-project-id }.firebaseapp.com",
        databaseURL: "https://{ your-project-id }.firebaseio.com",
        storageBucket: "{ your-project-id }.appspot.com",
    };
    firebase.initializeApp(config);

    firebase.database().ref('posts/').limitToLast(1).on('child_added', function(snapshot) {
        // Everytime the Firebase data changes, update the todos array.
        var data = snapshot.val();

        $('#application').append('<div class="message alert alert-success animated bounceIn">' + data + '</div>');
    });

    $.ajax({
        method: "POST",
        url: url + "/trigger-broadcast"
    });
</script>
```
