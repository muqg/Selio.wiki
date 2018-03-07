# Event
**Namespace:** [[selio|selio namespace]]
```PHP
class Event extends Base
```

The standard Selio Event object class. An instance of this class is provided to each of the subscribed functions or methods as a first and only argument when called. Any data passed to the subscribers should be provided via this object. Therefore, passing an object extending this class can provide additional data and methods to the subscribers.

```PHP
function __construct(string $name, $data, array $options = [])
```
- **$name** - The name of the event.
- **$data** - The event data that can be by the subscribers and then retrieved by the event holder.
- **$options** - The options used by the event object and/or provided to the subscribers.

## Properties
#### data
```PHP
public $data;
```
**Type:** mixed

Holds the event data that can be used manipulated by the subscribers and retrieved by the event holder.

---

#### name
```PHP
private $name = null;
```
**Type:** string

The event name.

---

#### subscription
```PHP
private $subscription = null;
```
**Type:** mixed

The subscription that is currently called. It is either a string name of a callable function or an array of object and its callable method name.

---

#### options
```PHP
private $options = [];
```
**Type:** array

The options used by the event object and/or provided to the subscribers.

---

## Methods
#### call
```PHP
public final function call($subscription)
```

Calls a subscribed function or method on the current event.

- **$subscription** - The [subscribed](#subscription) function or method. It is either a string name of a callable function or an array of object and its callable method name. The called subscription is passed `$this` event object as a first and only argument.

---

#### getName
```PHP
public final function getName() : string
```

Getter method for the event [name](#name).

---

#### getSubscription
```PHP
public final function getSubscription() : mixed
```

Getter method for the currently called [subscription](#subscription).

---