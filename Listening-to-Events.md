## **Setting Up an EventServiceProvider**

In order to add a listener to an event you’ll need to set up a new EventServiceProvider class.

Inherit the EventServiceProvider on your new EventServiceProvider class.

`class NewEventServiceProvider extends EventServiceProvider`

Add a protected $listen empty array variable

`protected $listen = [];`

## **Setting Up a Listener to an Event**

Put the event class in the $listen variable, set to an empty array.

```
protected $listen = [
    CreatedEvent::class => [
      
    ],
];
```

Inside the event empty array put the listener classes you want listening to the event.

```
CreatedEvent::class => [
      EventLogger::class,
      SyncToServer::class,
    ],
```


Example:

```
class NewEventServiceProvider extends EventServiceProvider
{
  protected $listen = [
    CreatedEvent::class => [
      EventLogger::class,
      SyncToServer::class,
    ],
    DeletedEvent::class => [
      EventLogger::class,
      DeleteFromServer::class,
    ],
  ];
}
```


