An `Event` is an arbitrary action to which `Delegate`s can subscribe.

First, define the `Event`

```java

public class BroadcastClass {
    
    // Type corresponds to the data type that this Event is bound to
    private static Event<Type> broadcastEvent = new Event<>();

    public static Event<Type> getEvent() { return broadcastEvent; }
}

```

Register a `Delegate` where you want it called

```java

private final Delegate<Type> receiverDelegate = new Delegate<>() {
    
    @Override
    public void execute(Type params) {
        // Code goes here
    }
};

BroadcastClass.getEvent.addListener(receiverDelegate);

```

To raise the event and trigger the execution of the code in the `Delegate`, call `raseEvent()` in the `Event` class

```java

Type someParam;
broadcastEvent.raiseEvent(param);

```

_Note_:By design, the broadcast happens on the same thread that it's called on.  For thread-safe events, use the `HandlerEvent`.  This class allows you to specify a custom`Handler` or use the default `Handler` to call the`Event` on.  