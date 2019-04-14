## Tutorial - Domino-Wallet

In this tutorial we are going to use domino-mvp to implement a simple wallet application that tracks the daily expenses.

### Prerequisites

* Intellij
* Java 8
* Maven
* Domino-ui for implementing the views.

### Project description

The application will include three main pages: **Income**, **Budget**, and **Expenses**, we will also need to start by implementing a layout.

In the income page the user can define an income and sets the income amount, the tax percentage, add list of deductions and a schedule for the income, then in the budget screen he can define a budget from a specific income for a specific category of expenses, while in the expenses screen he can add his daily expenses for each budget.

### Screens details

* #### Layout
![Layout](https://i.imgur.com/ErXL6QF.png)

The layout is simple, we need to implement a simple header, with a left side menu, and a center content panel, when we select a menu item from the left panel we open the designated screen in the center content panel, and we change the url to match the opened screen.

* #### Income
![Income](https://i.imgur.com/ViVa9Dk.png)

In the income screen we will display a simple data table that list all defined incomes, we will also have a button to add a new income.

when we click the new income button we should navigate to  new screen that contains a form to add a new income:

![new income](https://i.imgur.com/lgdCZA8.png)

in this screen we will fill in the title, amount, tax and the schedule of the income, and will also add a list of deductions to that income.

From the main income screen when ever the user double click on an income record we will open a screen that displays the details of the income in read-only mode, there will be an edit button, when clicked we switch to edit mode and show a save button, when save button is clicked we update the record and display it in read-only mode again.

![income details](https://i.imgur.com/D7lHbbL.png)


* #### Budget

![budgets screen](https://i.imgur.com/7RUtqt4.png)

The budget screen will be the same as the income screen but simpler, since we dont have any sub-items list in this one, so we only implement a simple form for add a new budget, in this form we will set a ttile for the budget, an amount and select one of the predefined incomes.

* #### Expenses

![Expenses](https://i.imgur.com/uqKBUmb.png)

in this screen we will simply add a new expenses record, by filling in the amount, the description , date ,and select a specific budget to link this record with.

> Note that in this tutorial we are not going to explain the UI details unless it is something we need to understand to make idea clear in the mvp context.


### The source code for this tutorial will be available as a github repository.

### The implementation

#### Creating the project:

In this part we will create a new domino-mvp application and confirm it compile and runs successfully.

##### Steps 

* In a folder of your choice execute the following command to generate a project from the domino-mvp archetype
```
mvn archetype:generate \
-DarchetypeGroupId=org.dominokit.domino.archetypes \
-DarchetypeArtifactId=domino-gwt-app-archetype \
-DarchetypeVersion=1.0-rc.4-SNAPSHOT
```
* When asked to input a group id fill the the following : `org.dominokit.tutorials`
* For artifact id fill : `wallet`
* Version leave as is : `1.0-SNAPSHOT`

* Once the command is completed a folder `wallet` will be created, cd into the folder `cd wallet`.
* Run `mvn clean install` this should build the project for you.
* When the project build completes successfully, find the project `README.md` and follow the steps inside to run the application - the readme will list more than one way to run the application, you can pick anyone -
* Following the readme steps when we open the browser we will end up with an empty page, since this is a new empty project all we got is some logs in the browser console., we should see something like this :

![Logs](https://i.imgur.com/Sn9BNXy.png)

* After confirming the application is running, shutdown the application.
* in the application folder copy the `runConfigurations` folder inside the `.idea` - if not visible enable show hidden files option -, this will prepare some ready to use run-configuration for the intellij IDE.

* Open the project in intellij.
* From intellij run drowpdown select `development` and run, this will run the application in development mode, in which it will run the gwt codeserver and the vertx server.

> if intellij asks for an sdk to be set-up please setup java 1.8 sdk and make sure to re-execute the development run action.

With this now you have a domino-mvp application ready for development and you can run/stop it directly from your intellij IDE.


#### Creating the first Module **Layout**:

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
