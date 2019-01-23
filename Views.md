### Views

Views in domino-mvp are the UI part of the module, a view defines what kind of content to be rendered in the browser, any presenter that extends from `ViewBaseClientPresenter` will have to be linked with a view through an interface, the presenter never have direct access to the view implementation which is injected by the framework, but will interact with the view using the view interface.

Views interfaces extends from `View` interface, this interface has Sub interfaces types with extended functionality, the most used sub type is the `ContentView` which must provide a single content element, which will represent the root element of the view content.

the methods in the view interface are for the presenter to call when ever it needs to interact with the view.

Sample : 

```java
public interface PersonView extends ContentView{
    void setName(String personName);
}
```

an implementation of this interface should be annotated with `@UiView` and specifying to what presenter it belongs. Sample : 

```java
@UiView(presentable = PersonPresenter.class, proxy = true)
public class PersonViewImpl implements PersonView {

    private HTMLDivElement root = div().asElement();

    @Override
    public void setName(String personName) {
        root.textContent = personName;
    }

    @Override
    public Content getContent() {
        return (Content<HTMLDivElement>) () -> root;
    }
}
```

with this the framework will link this view with the right presenter, and when the present reveals it content, it will append to the dom what ever element is returned from the `getContent` method.

> Notice if we are using `@PresenterProxy` annotation on the presenter then we need to link the view to the generated presenter not the annotated one, e.g :  `PersonPresenter_Proxy` or we can use the class annotated as `@PresenterProxy` but we specify in the view that this is a proxy in the `@UiView` annotation e.g use :
`@UiView(presentable = PersonPresenter.class, proxy = true)`

inside the presenter you always have access to the `view` field which is the view instance.

#### UI handlers

The view interface is how presenters interact with presenters without having access to its implementation, we need the same thing for views to interact with presenters, this is what we call UI handlers.

the `UiHandlers` is a marker interface, to implement UI handlers create an interface that extends the `UiHandlers` interface and add what ever methods in it. then make your view interface extends the interface `HasUiHandlers` passing your created UiHandlers interface as a generic type, this will add the method `setUihandlers` to your view.

in the presenter create an implementation of the created Uihandlers interface and pass it to the view using the `setUiHandlers` method, in the view implementation now you can call methods from the injected ui handlers implementation.

to make things easier, you can make your presenter implements the created ui handlers interface and, the domino-mvp framework will auto check if the view implements the `HasUiHandlers` interface and your presenter implements the `UiHandlers` interface it will automatically inject the presenter as the ui handlers of the view and will call `setUiHandlers` for you in the presenter initialization phase.

Sample : 

Presenter

```Java
@PresenterProxy
public class PersonPresenter extends ViewBaseClientPresenter<PersonView> implements PersonView.PersonUiHandlers {
    @Override
    public void onDeletePerson(String name) {
        //the user interacted with the view to delete a person, do the actuall delete here.
    }
}
```
View interface

```java
public interface PersonView extends ContentView, HasUiHandlers<PersonView.PersonUiHandlers> {
    void setName(String personName);

    interface PersonUiHandlers extends UiHandlers{
        void onDeletePerson(String name);
    }
}
```

View implementation

```java
@UiView(presentable = PersonPresenter_Proxy.class)
public class PersonViewImpl implements PersonView {

    private HTMLDivElement root = div().asElement();
    private PersonUiHandlers uiHandlers;

    @Override
    public void setName(String personName) {
        root.textContent = personName;
        
        //something happened to delete the user 
        uiHandlers.onDeletePerson(personName);
    }

    @Override
    public Content getContent() {
        return (Content<HTMLDivElement>) () -> root;
    }

    @Override
    public void setUiHandlers(PersonUiHandlers uiHandlers) {
        this.uiHandlers = uiHandlers;
    }
}
```


 