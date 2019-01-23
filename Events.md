### Events

Events in domino-mvp are statically typed, which means an event is will defined using an interface, each event provide a statically will defined context, think of the context as the event data with a will defined structure, an event context can even provide an api to be called.

Presenters can publish events and listen to events, an inactive presenter registering a listener for an event will be activated upon publishing of the event.

a domino-mvp event is an interface that extends `DominoEvent` with a generic type that extends `EventContext`

Sample : 

```java
public interface LayoutReadyEvent extends DominoEvent<LayoutReadyEventContext>{
}
```

```java
public interface LayoutReadyEventContext extends EventContext {
}
```

in this sample the event context has no data and provides no functionality except informing the listeners when the layout is ready.

Sample : 
```java
public interface LoginEvent extends DominoEvent<LoginEventContext>{
}
```

```java
public interface LoginEventContext extends EventContext {
    User getUser();
}
```

this is a more interesting event that should be fired when the user logs in, the event context can provide the logged in user object as the event data.

There is only one single Event that is predefined in domino-mvp, which is the `MainDominoEvent` and its context `MainEventContext`, the context does not provide any data or methods to call, but this event is fired right when the framework finish configuring all the modules and runs all the startup tasks. this event indicate the main event of the application.

#### Firing events

To fire an event we use `DominoEvents` class, we statically call `fire` method passing our event type - the event interface class - and the an implementation of the event and its context. and events are always async and has no order of execution.

Sample : 

```java
        DominoEvents.fire(LoginEvent.class, new LoginEvent() {
            @Override
            public LoginEventContext context() {
                return new LoginEventContext() {
                    @Override
                    public User getUser() {
                        return new User();
                    }
                };
            }
        });
```

or the lambda version

```java
DominoEvents.fire(LoginEvent.class, () -> User::new);
```

in a presenter you can use the shortcut method `fireEvent`. Sample : 

```java
fireEvent(LoginEvent.class, () -> User::new);
```

#### Listening to events

Even though you can fire events from any where in domino-mvp, but you can only listen to events inside the presenters.

we can listen to events in a presenter using the `@ListenTo` annotation. Sample

```java
    @ListenTo(event = LoginEvent.class)
    public void onUserLoggedIn(LoginEventContext eventContext){
        User user = eventContext.getUser();
    }
```

when ever this event is fired the method will be called.

we can listen to as many events as we want, and domino-mvp will search for methods annotated with `@ListenTo` recursively in the presenter and it super classes. 
