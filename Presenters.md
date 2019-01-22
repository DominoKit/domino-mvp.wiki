#### Presenter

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

 
#### Presenter command

Since manually creating and instance of a presenter using the `new` keyword will not initialize the presenter properly, and will not inject the view into the presenter we need a way to obtain and instance of a presenter to call any of its public API, presenter commands does this, each presenter comes associated with a presenter command, a presenter command will be auto generated and will have the name that is same as the presenter with the `Command` postfix.

example

for presenter :

```java
@Presenter
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
}
```

the generated command will be :

```java
@Command
public class SamplePresenterCommand extends PresenterCommand<SamplePresenter> {
}
```

Using a presenter command

```java
new SamplePresenterCommand()
   .onReady(presenter -> //call some presenter api with this instance)
   .send();
```

this will make sure the presenter is properly initialized before the `onReady` handler is called.

domino-mvp internally depends on presenter commands in many of its parts.

#### Presenter proxy

Even though we can always override the presenter super class method to work with presenters bu there is a declarative way to deal with presenters that makes working with them easier and adds some interesting features, this is called a presenter proxy, presenter proxy works as a super class for the actual presenter which will be automatically generated from the presenter proxy.

the simplest presenter proxy looks like a normal presenter : 

```java
@PresenterProxy
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
}
```
this looks like a normal presenter, which is true the generated presenter will almost look the same, this will generate the following presenter :

```java
@Presenter
public class SamplePresenter_Proxy extends SamplePresenter {
}
```
lets spice the things a little 


##### @OnInit

lets add 2 methods in the proxy and annotate them with `@OnInit`

```java
@PresenterProxy
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {

    @OnInit
    public void initFoo(){
        //do some initialization here
    }

    @OnInit
    public void initBar(){
        //do some initialization here
    }
}
```

the generated presenter will look like this :

```java
@Presenter
public class PageAPresenter_Proxy extends PageAPresenter {
  @Override
  protected void onActivated() {
    initFoo();
    initBar();
  }
}
```

the `onActivated` now is implemented and calls both annotated methods in the order of deceleration on the class, you annotate as many as you wish init methods in the proxy.

> Annotated methods in super classes will be also included.

##### @OnReveal , @OnRemove

these tow annotations allows you any number of methods to be called by the `revealHandler`/`removeHandler`, sample : 

```java
@PresenterProxy
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
    @OnReveal
    public void applyFoo(){
        //view is revealed, apply something
    }

    @OnReveal
    public void applyBar(){
        //view is revealed, apply something
    }

    @OnRemove
    public void cleanUpFoo(){
        //view is removed, cleanup something
    }

    @OnRemove
    public void cleanUpBar(){
        //view is removed, cleanup something
    }
}
```

the generated code will be : 

```java
@Presenter
public class PageAPresenter_Proxy extends PageAPresenter {
  @Override
  public DominoView.RevealedHandler getRevealHandler() {
    return ()-> {
      applyFoo();
      applyBar();
    } ;
  }

  @Override
  public DominoView.RemovedHandler getRemoveHandler() {
    return ()-> {
      cleanUpFoo();
      cleanUpBar();
    } ;
  }
}
```

now the methods are called inside the correct handler in the order of deceleration.

> Annotated methods in super classes will be also included.

#### @Slot

This annotation on class level will define the reveal slot for the presenter

Sample

```java
@PresenterProxy
@Slot("content")
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
}
```

the generated code will be : 

```java
@Presenter
@Slot("content")
public class SamplePresenter_Proxy extends SamplePresenter {
  @Override
  public String revealSlot() {
    return "content";
  }
}
```

Notice how the annotation is being copied to the generated class to be picked up by other processors.

### Routing presenters

By default in domino-mvp you can activate presenters by firing/listing on domino-events, using presenters commands, or registering a listener for the url changes in a startup task, but with the presenter proxy you dont need to write this routing code, instead you can use the declarative annotations : 

#### @AutoRoute

this annotation will generate the required code to listen on the url changes and and activate the presenter based on a token and a filter for the token, Sample : 

```java
@PresenterProxy
@AutoRoute(token="watch-list/movies")
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
}
```

this code will generate the following startup task

```java
@StartupTask
public class SamplePresenter_ProxyHistoryListenerTask implements ClientStartupTask {
  @Override
  public void execute() {
    ClientApp.make().getHistory().listen(TokenFilter.exactMatch("watch-list/movies"), state -> {
       new SamplePresenter_ProxyCommand().onPresenterReady(presenter -> {
      } ).send();
    } );
  }
}
```

this code will listen for the browser url, and only when it is exactly matches the token specified it will activate the presenter by sending a command.

#### @OnRouting

If you wish to do some work when ever a routing to the presenter happens you can add any number of methods annotated with this annotation, Sample : 

```java
@PresenterProxy
@AutoRoute(token="watch-list/movies")
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
    @OnRouting
    public void doFoo(){
        //do something here
    }

    @OnRouting
    public void doBar(){
        //do something here
    }
}
```

the generated code will be : 

```java
@StartupTask
public class SamplePresenter_ProxyHistoryListenerTask implements ClientStartupTask {
  @Override
  public void execute() {
    ClientApp.make().getHistory().listen(TokenFilter.exactMatch("watch-list/movies"), state -> {
       new SamplePresenter_ProxyCommand().onPresenterReady(presenter -> {
        presenter.doFoo();
        presenter.doBar();
      } ).send();
    } );
  }
}
```

the methods will be called when ever the routing happens in the order of deceleration.

> Annotated methods in super classes will be also included.

#### @FilterToken

by default all routing happens with exact match of token, but this can be customized using this annotation on a `static` method that returns a different TokenFilter, this needs to be static since it will be called before the presenter is actually activated or created. Sample : 

```java
@PresenterProxy
@AutoRoute(token="watch-list/movies")
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
    @FilterToken
    public static TokenFilter filter(String token){
        return TokenFilter.startsWith(token);
    }
}
```

the generated code will be like : 

```java
@StartupTask
public class SamplePresenter_ProxyHistoryListenerTask implements ClientStartupTask {
  @Override
  public void execute() {
    ClientApp.make().getHistory().listen(SamplePresenter_Proxy.filter("watch-list/movies"), state -> {
       new SamplePresenter_ProxyCommand().onPresenterReady(presenter -> {
      } ).send();
    } );
  }
}
```

notice how the `exactMatch` now is changed to a call to the annotated method that returns a `TokenFilter`

> the processor will recursively look for a static method annotated as `@FilterToken` starting from the class annotated with `@PresenterProxy` down into the super classes until it find the first match.

##### Passing path parameters

The token can accept variable parameters values for paths part, query parameters part, and fragments part

example token `/path1/:pathParameter/path3?param1=value1&param2=:value2Param&param3=value3#fargment1/:fragmentParam/fragment3`

in the above token all parts starts with `:` means that the token can accept any value as a substitute for these parameters

example : 

`@AutoRoute(token = "watch-list/movies/:movieName")`

an exact match will accept any value for the `movieName`
so all the following will actually route to the presenter : 

`watch-list/movies/alians`

`watch-list/movies/titanic`

`watch-list/movies/galdiator`

`watch-list/movies/xyz`

> Most of the token filters will accept and will work with variable parameters in the token, but some will not, like `TokenFilter.containsPaths` which cant determine which part of the token to be normalized with parameter as it takes a set of paths as an argument.

#### Obtaining path parameters and fragment parameters
#### @RoutingState

when a routing happens you can always obtain an instance of the state token that was responsible of the routing, by obtaining this state you read the passed variable parameters and query parameters from the token, use the `@RoutingState` annotation on a set method to set the routing state into any field you defined in the presenter proxy. Sample

```java
@PresenterProxy
@AutoRoute(token="watch-list/movies/:movieName")
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
    
    private DominoHistory.State state;

    @RoutingState
    public void setState(DominoHistory.State state){
        this.state = state;
    }

    @OnRouting
    public void doSomethingWithTheState(){
        state.normalizedToken().getPathParameter("movieName");
    }
}
```

with this you will obtain an instance of the state, the `State` has lots of useful methods to deal with history, we will talk more about this when we talk about dealing with history api in domino-mvp, but now we are interested in the `NormalizedToken` from the state, this contains normalized token and all path and fragment parameters obtained from the URL token, see how we were able to get the movie name from the normalize token.

to get a fragment parameter use `state.normalizedToken().getFragmentParameter("paramName");`

Query parameters are accessible from the actual token so just use `state.token().getQueryParameter("paramName")`


#### Revealing the view

The routing we did before did not attempt to reveal the presenter view content in the page, this because we didnt direct the presenter to do so, we can manually reveal the content using the `reveal()` or `revealInSlot` methods.

the `reveal` method will reveal the view in the slot defined by the `revealSlot` method, while `revealInSlot` will allow you to dynamically pick the slot in which the view will be revealed.

we can enable auto revealing the view in a declarative way.

#### @AutoRveal

using this annotation will require the `@Slot` annotation to be added on the class or the method `revealSlot` to be implemented, when we add this annotation on the class then when the routing happens the view will be automatically revealed in the designated slot. Sample

```java
@AutoRoute(token="watch-list/movies/:movieName")
@AutoReveal
@Slot("content")
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {
}
```

the generated code will be like this

```java
@StartupTask
public class SamplePresenter_ProxyHistoryListenerTask implements ClientStartupTask {
  @Override
  public void execute() {
    ClientApp.make().getHistory().listen(TokenFilter.exactMatch("watch-list/movies"), state -> {
       new SamplePresenter_ProxyCommand().onPresenterReady(presenter -> {
        presenter.reveal();
      } ).send();
    } );
  }
}
```

notice the call to the reveal method of the presenter.

#### @OnBeforeReveal

Sometimes we need some control over the auto reveal, this is what the `@OnBeforeReveal` annotation is used for, when this annotation is added on a method that returns a `boolean` it will be evaluated before revealing the view if it returns `true` the reveal will happens, otherwise the view will not be revealed. Sample

```java
@AutoRoute(token="watch-list/movies/:movieName")
@AutoReveal
@Slot("content")
public class SamplePresenter extends ViewBaseClientPresenter<ViewInterface> {

    @OnBeforeReveal
    public boolean validateOnReveal(){
        // true  : will reveal the view.
        // false : view will not be automatically revealed
        return true;
    }
}
```












