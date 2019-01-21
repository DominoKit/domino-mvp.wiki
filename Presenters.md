Presenters are classes that holds the business logic part of a domino-mvp module, it should not hold UI code, in a presenter you can do server calls, implement validation, route from one presenter to another and fire events...etc.

The simplest presenter in a domino-mvp module should look like this :

```java
@Presenter
public class SimplePresenter extends BaseClientPresenter {  
}
```

To create a presenter extend from `BaseClientPresenter` and add the `@Presenter` annotation, of course such presenter does nothing and it is not even linked with a view, such simple presenters can e useful for adding some logic to control other presenters, but it is not common to use such presenters.

The only interesting super method in such a presenter is the `onActivated` method, presenters in domino-mvp are singletons by default, and this method will be called after the first time this presenter is created.

a presenter instance will be created on the first time a routing happens to that presenter or on the first event received by the presenter, we will talk more about listening to events later.

You can make a presenter more interesting by linking a presenter to a view, a sample presenter linked to a view should like this :

```java
@Presenter
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
}
```
this time we extend from `ViewBaseClientPresenter` with a generic type, the generic type is an interface that represent the contract between the presenter and the view implementation, the presenter itself has direct link to the view implementation, it is the responsibility of the domino-mvp framework to inject a view implementation instance into the presenter, but the presenter will always deal with the view through the view interface, more about the views when we reach that part.

Now in addition to the `onActivated` super method we have few more :

`revealSlot` : should return a string represent the key of the slot where the content of this presenter view will be added in the page, think of a slot as a named area in the page that can accept other content. - left empty in the super class -

`reveal` : calling this method will reveal the content of the view in the slot defined by `revealSlot` method. - implemented in the super class -

`getRevealHandler` : returns a handler that will be called when the view content is attached to the dom. - returns null in super class -

`getRemoveHandler` : returns a handler that will be called when the view content is detached from the dom. - returns null in super class - good for clean-up tasks.

> for using these method the view interface should extend from `ContentView` more about this when we talk about the views.

 

