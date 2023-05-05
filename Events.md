# Register Listener

To interact with events, you need to create a listener.

```kotlin
import fr.valentin.lib.vallib.event.Listener

class EventListener: Listener() {

}
```

To intercept an event, you need to add a function with the annotation `@EventHandler`.
And define, in the first argument, your event targeted class :

```kotlin
import fr.valentin.lib.vallib.event.Listener
import fr.valentin.lib.vallib.event.EventHandler

class EventListener: Listener() {

  @EventHandler
  fun onMyCustomEvent(event: MyCustomTargetedEvent) {
    println("Event called !")
  }

}
```

After that, you need to register this listener in the EventRegister object:

```kotlin
EventRegister.registerListener(EventListener())
```