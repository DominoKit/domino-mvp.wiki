When we explained presenters we explained what are slots, how we register them, and what are the pre-defined slot types, meanwhile presenters responsible about registering slots, views are responsible about creating them, when we add `@RegisterSlots` to the presenter we will get an interface generated that can be extended by the view interface, this force the view implementation to implement the methods to create the slots, Example :

The proxy register slots

```java
@PresenterProxy(name = "shell")
@AutoRoute()
@AutoReveal
@Slot(PredefinedSlots.BODY_SLOT)
@RegisterSlots({"left-panel", "content"})
public class ShellProxy extends ViewBaseClientPresenter<ShellView> {

}
```

An interface is generated

```java
import org.dominokit.domino.api.client.mvp.slots.IsSlot;

public interface ShellProxySlots {
  IsSlot<?> getLeftPanelSlot();

  IsSlot<?> getContentSlot();
}
```

Which we extend in the view

```java
public interface ShellView extends ContentView, ShellProxySlots {

}
```

And implement in the view implementation

```java
@UiView(presentable = ShellProxy.class)
public class ShellViewImpl extends BaseElementView<HTMLDivElement> implements ShellView{

    private Layout layout= Layout.create("Book store");

    @Override
    public HTMLDivElement init() {
        return layout.element();
    }

    @Override
    public IsSlot<?> getLeftPanelSlot() {
        return SingleElementSlot.of(layout.getLeftPanel());
    }

    @Override
    public IsSlot<?> getContentSlot() {
        return SingleElementSlot.of(layout.getContentPanel());
    }
}
```

And this completes the cycle of slots registration