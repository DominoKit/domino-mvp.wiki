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
@UiView(presentable = PersonProxy.class, proxy = true)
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

with this the framework will link this view with the right presenter, and when the present reveals it content, it will append to the DOM what ever element is returned from the `getContent` method.

> Notice if we are using `@PresenterProxy` annotation on the presenter then we need to link the view to the generated presenter not the annotated one, e.g :  `PersonProxy_Presenter` or we can use the class annotated as `@PresenterProxy` but we specify in the view that this is a proxy in the `@UiView` annotation e.g use :
`@UiView(presentable = PersonProxy.class, proxy = true)`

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
public class PersonProxy extends ViewBaseClientPresenter<PersonView> implements PersonView.PersonUiHandlers {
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
@UiView(presentable = PersonProxy_Presenter.class)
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

#### BaseElementView

When we directly implement `ContentView` we are implementing the raw interface, which means there will be a lot of wiring that we need to do to make the view works as expected with its presenter, for example, by directly implementing `ContentView` we have to implement the wiring to tell the presenter when our view attached/detached from the DOM, also how does our view recreate the content when ever it needs re-render.

The `BaseElementView` is a generic abstract class that implements all this wiring for you, in most of the cases you will need to extend from this class, and there will be some abstract method you need to implement like `init` and `createRoot`.

in the `createRoot` you create and return the element that represent the root element of the view, in the `init` you receive the created element to initialize it with the desired content. the reset in the view remains the same. Sample

```java
@UiView(presentable = SampleProxy_Presenter.class)
public class PersonViewImpl extends BaseElementView<HTMLDivElement> implements PersonView {


    private PersonUiHandlers uiHandlers;

    @Override
    public void setName(String personName) {
        root.textContent = personName;

        //something happened to delete the user

        uiHandlers.onDeletePerson(personName);
    }

    @Override
    protected void init(HTMLDivElement root) {
        root.textContent = "No name specified yet";
    }

    @Override
    public HTMLDivElement createRoot() {
        return div().asElement();
    }

    @Override
    public void setUiHandlers(PersonUiHandlers uiHandlers) {
        this.uiHandlers = uiHandlers;
    }
}
```

this view will automatically inform the presenter when ever its root element is attached/detached from the DOM, and will automatically re-drawn when it is requested to be revealed again.

there is only few cases when you cant extends from `BaseElementView` such as when the view does not have a single root element, like layout that consist of several sections appended to the page body.

#### Slots

In presenters we can call `reveal` and `revealInSlot`, reveal will reveal the view in the slot defined by the presenter returned by `revealSlot` method, while revealInSlot` allow revealing the view in a custom slot.

Slots are names areas in the page, you can create a slot from any element in the page, Slot can be registered using the `SlotRegistry` by calling `registerSlot(String key, Slot slot)` so basically you pass a key and an implementation of `Slot` where `Slot` is an interface with a single method `updateContent(Content content)`.

meanwhile `Slot` is a raw interface the framework has some useful implementations, like `SingleElementSlot` and `AppendElementSlot` , the first is designed to allow one content to be added to the element wrapped in the slot, which means every time the content is updated the old content will be removed and the new content will be added.
the other one will always append the new content to the wrapped content and will not remove the old content, the clearing of the old is left for the implementation of the view.

There is one slot that is predefined by the framework named `document-body` which is the body element slot that accept a single element.

Sample : 

```java
SlotRegistry.registerSlot("content", SingleElementSlot.of(layout.getContentPanel()));
SlotRegistry.registerSlot("menu", SingleElementSlot.of(layout.getLeftPanel()));
SlotRegistry.registerSlot("settings", AppendElementSlot.of(layout.getRightPanel()));
```

the views implementations that extends from the `BaseElementView` will have to register slot using the template method `getSlots` inherited from the base class, 

Sample : 

```java
    @Override
    public SlotsEntries getSlots() {
        return SlotsEntries.create()
                .add("content", SingleElementSlot.of(root))
                .add("details", SingleElementSlot.of(detailsContainer));
    }
```

Slots works like stacks, you can always register slots with the same name wrapping different elements, when you register a new slot with a name that is already registered you will be overriding the old slot until the new added slot is removed, then the old slot will become the active slot. Sample : 

Assume we registered two slots, slot `content` wrapping `elementA` and slot `left` wrapping element `elementB` then `elementA` will be the active `content` slot and `elementB` is the active `left` slot, when ever a view is reveled in the content slot it will be shown in the inside `elementA`.

now if we register a new slot `content` wrapping `elementC`, then `elementC` will become the active `content` slot, when ever a view is revealed in the content slot it will be shown inside `elementC` now.

now if we call `SlotRegistry.removeSlot("content")` we will be removing the content slot that wraps `elementC` and `elementA` will become the active content slot again. if we call remove again we will remove the content slot completely.

For views that extends from `BaseElementView` when ever the view is revealed it will automatically register the slots returned from the `getSlots` method and when the view is removed from the DOM it will automatically remove these slots.



 