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

# Create Event

# Run Event

To run an event, you need to call the run event function :
```kotlin
EventRegister.runEvent(MyCustomTargetedEvent())
```

`EventRegister.runEvent` returns `true` if the event is passed.<br/>
You can intercept it like that:
```kotlin
if(EventRegister.runEvent(MyCustomTargetedEvent())) {
  println("Event passed with success !")
} else {
  println("Event cancelled")
}
```

If you want to execute every super class event of your object, you can add a second parametter :
```kotlin
EventRegister.runEvent(SuperBasicEvent("./data.mdb"), true)
```

In this case, if you have an event structure like that, it runs every superclass event handler :
```kotlin
open class BasicEvent: Event, Cancellable {
    override var cancel: Boolean = false
}

data class SuperBasicEvent(val src: String): BasicEvent()
```

It runs :
```kotlin  
  @EventHandler
  fun onMyCustomSuperBasicEvent(event: SuperBasicEvent) {
    println("Event called !")
  }

  @EventHandler
  fun onMyCustomBasicEvent(event: BasicEvent) {
    println("Super class event called too !")
  }
```
