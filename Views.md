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


 