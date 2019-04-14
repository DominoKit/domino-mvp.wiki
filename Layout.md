### Layout

Before we start implementing the layout we need to understand few things about it.
First we know that the layout is only created once between page refreshes, also we know that independent of the url entered in the browser and when ever the layout is activated there is no need to keep listening for url changes in the layout.

another thing we need to know is that the layout defines the center area to display screens content, which means the layout needs to expose a slot for the center area.

The left side menu will do one job, which is to change the browser url to point to the desired screen. and finally this layout is quit simple and we dont have any logic that we need to execute on the server and so we will use the single module archetype for this module.

##### Steps

The project contains tow shell files that can be used to quickly create a module, they save you the effort to copy paste or type the group-id , artifact id or version and many other parameters.

> if the commands are not executable please use `chmod 777 ` followed by command file name to give it execute permissions.

* In the root folder of the project execute the following command `./single-module.sh layout` , answer any question with its default value.
this will create a new module for you, the new module contains generated classes out of the box. we will clean it up a bit now.

* The new layout module will be created in the root project, from the new layout delete the following packages since we dont need them in this module :
`org.dominokit.tutorials.layout.client.services`, `org.dominokit.tutorials.layout.shared.request`, `org.dominokit.tutorials.layout.shared.response`.

* Open the `LayoutProxy` class it should contain the following source

```java
@PresenterProxy
@AutoRoute(token = "layout")
@Slot(DOCUMENT_BODY)
@AutoReveal
@OnStateChanged(LayoutEvent.class)
public class LayoutProxy extends ViewBaseClientPresenter<LayoutView> {

    private static final Logger LOGGER = LoggerFactory.getLogger(LayoutProxy.class);

    @OnInit
    public void onLayoutInit(){
        LOGGER.info("Layout initialized");
    }

    @OnReveal
    public void onLayoutRevealed() {
        LOGGER.info("Layout view revealed");
    }
}
```

we need to edit this code in order to address the points we discussed about the layout, we will be editing the following classes:

`org.dominokit.tutorials.layout.client.presenters.LayoutProxy`

`org.dominokit.tutorials.layout.client.views.ui.LayoutViewImpl`

`org.dominokit.tutorials.layout.client.views.LayoutView`


* Change the `@AutoRoute(token = "layout")` annotation to `@AutoRoute(routeOnce = true)`, we omit the token because we need the layout to be activated for any url, we also need the layout to be activated only once we open the application this is why we added `routeOnce = true`, notice that the `@Slot(DOCUMENT_BODY)` annotation which means that the layout will be added to the document body when revealed.

* Add the `@Singleton` since we dont need to have more that a single layout instance at the same time.

* delete the auto generated methods `onLayoutInit` and `onMenuItemSelected`, we dont need these methods.

the presenter should look like this after the modifications

```java
@PresenterProxy
@AutoRoute(routeOnce = true)
@Singleton
@Slot(DOCUMENT_BODY)
@AutoReveal
@OnStateChanged(LayoutEvent.class)
public class LayoutProxy extends ViewBaseClientPresenter<LayoutView> {

    private static final Logger LOGGER = LoggerFactory.getLogger(LayoutProxy.class);

}
```

* Open the `LayoutViewImpl` class, it will include the following code

```java
@UiView(presentable = LayoutProxy.class)
public class LayoutViewImpl extends BaseElementView<HTMLDivElement> implements LayoutView{

    @Override
    public void init(HTMLDivElement root) {
        root.appendChild(h(1).textContent("Hello World! from module : Layout").asElement());
    }

    @Override
    public HTMLDivElement createRoot() {
        return div().asElement();
    }
}
```
We will edit this class and implement a simple layout using domino-ui.

* Define a `Layout` field : `private Layout layout;`
* initialize the layout in the `createRoot` method
```java
    @Override
    public HTMLDivElement createRoot() {
        this.layout = Layout.create("Wallet");
        return layout.asElement();
    }
```
* Delete the content of the `init` method.

Next we are going to define a new slot to represent the layout center content.

* Override the method `getSlots` and use the `SlotEntries` class to register a new slot for the layout content panel.

```java
    @Override
    public SlotsEntries getSlots() {
        return SlotsEntries.create()
                .add("content", SingleElementSlot.of(this.layout.getContentPanel()));
    }
```
When we are done the class should look like this

```java
@UiView(presentable = LayoutProxy.class)
public class LayoutViewImpl extends BaseElementView<HTMLDivElement> implements LayoutView {

    private Layout layout;

    @Override
    public void init(HTMLDivElement root) {

    }

    @Override
    public SlotsEntries getSlots() {
        return SlotsEntries.create()
                .add("content", SingleElementSlot.of(this.layout.getContentPanel()));
    }

    @Override
    public HTMLDivElement createRoot() {
        this.layout = Layout.create("Wallet");
        return layout.asElement();
    }
}
```

Next we are going to tryout what we have done so far.

* Open the `pom` file of the `wallet-frontend` module and add the layout module as dependency
```
        <dependency>
            <groupId>org.dominokit.tutorials</groupId>
            <artifactId>layout</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.dominokit.tutorials</groupId>
            <artifactId>layout</artifactId>
            <version>1.0-SNAPSHOT</version>
            <classifier>sources</classifier>
        </dependency>
```
* Rebuild the project.

* Run the application using the `development` run command.

* When the run is completed access the application on the reported port from the server run terminal, by defualt is `http://localhost:8080`

When you access the application you should see the layout in the page.

> You also need to notice that the log should show something like this by now :

![logs2](https://i.imgur.com/m4S1Qv6.png)

> if the layout didnt appear or you didnt see the log then it is most probably a caching issue, this might happen every time you add a new module, fix this visit codeserver at `http://localhost:9876` and click the clean button, then go back to your application at `http://localhost:8080` when the code server finish compilation then the page should be updated.

Next we are going to add the menu to our layout, our menu is simple, we will use domino-ui to build the menu, each menu item when clicked will report to the layout proxy what token to be used then the proxy will update the browser url.

* Open the `LayoutView` interface and define the following inner interface inside it: 
```java
    interface LayoutUiHandlers extends UiHandlers{
        void onMenuItemSelected(String token);
    }
```

* Make the `LayoutOutView` also extends the `HasUiHalders<LayoutUiHandlers>`

* Implement the missing `setUiHandlers` method in the `LayoutViewImpl` to assign the UiHandlers to a field.

The interface now should look like this : 
```java
public interface LayoutView extends ContentView, HasUiHandlers<LayoutView.LayoutUiHandlers> {

    interface LayoutUiHandlers extends UiHandlers{
        void onMenuItemSelected(String token);
    }
}
```

and the implementation should look like this : 
```java
@UiView(presentable = LayoutProxy.class)
public class LayoutViewImpl extends BaseElementView<HTMLDivElement> implements LayoutView {

    private Layout layout;
    private LayoutUiHandlers uiHandlers;

    @Override
    public void init(HTMLDivElement root) {

    }

    @Override
    public SlotsEntries getSlots() {
        return SlotsEntries.create()
                .add("content", SingleElementSlot.of(this.layout.getContentPanel()));
    }

    @Override
    public HTMLDivElement createRoot() {
        this.layout = Layout.create("Wallet");
        return layout.asElement();
    }

    @Override
    public void setUiHandlers(LayoutUiHandlers uiHandlers) {
        this.uiHandlers = uiHandlers;
    }
}
```
* Make the `LayoutProxy` implements the `LayoutUiHandlers` interface like the following : 
```java
@PresenterProxy
@AutoRoute(routeOnce = true)
@Singleton
@Slot(DOCUMENT_BODY)
@AutoReveal
@OnStateChanged(LayoutEvent.class)
public class LayoutProxy extends ViewBaseClientPresenter<LayoutView> implements LayoutView.LayoutUiHandlers {

    private static final Logger LOGGER = LoggerFactory.getLogger(LayoutProxy.class);

    @Override
    public void onMenuItemSelected(String token) {
        history().fireState(token);
    }
}
```

* Open the `LayoutViewImpl` and add the following code in the `init` method
```java
    @Override
    public void init(HTMLDivElement root) {
        Tree menu = Tree.create("Menu")
                .appendChild(TreeItem.create("Income")
                        .addClickListener(evt -> {
                            uiHandlers.onMenuItemSelected("income");
                        })
                )
                .appendChild(TreeItem.create("Budgets")
                        .addClickListener(evt -> {
                            uiHandlers.onMenuItemSelected("budgets");
                        })
                )
                .appendChild(TreeItem.create("Expenses")
                        .addClickListener(evt -> {
                            uiHandlers.onMenuItemSelected("expenses");
                        })
                );

        layout.getLeftPanel()
                .appendChild(menu);
    }
```
* Rebuild the project.

* If the app is still running, refresh the page and you should see the menu, click on the menu items and check the change in the url.

![menu](https://i.imgur.com/rsJyX6n.png)

With this we have completed the implementation of the layout.

***

Next : 

* [[Income]]