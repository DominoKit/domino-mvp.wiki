# Testing
Domino-mvp encourage writing the application in a modular way, one of the advantages of modularity is easy testing since you write decoupled module you can test one module at a time in regards with its relation or dependency to other modules.

![Module dependency](https://i.imgur.com/ExfaE0A.png)

In this part of the documentation we will focus on testing the front-end part of a domino-mvp module as it is the important part that handles the navigation and business logic.

In a generated domino-module there will be a test package with a proper setup for testing, the setup includes a TestSuite that collect the modules under the test nothing special here, and a test class with the name that is th module name with a `Test` postfix, for example if the module name is `ContactsClientModule` then the test class is `ContactsClientModuleTest` the thing that we need to notice in this class is the annotation `@ClientModule`, what this annotation do is converting our test class into a domino module that only exists in the tests, since we are testing one module at a time and we fake other modules we use the test as the fake module, for example from the graph above module A depends on module B and Module C, but we are testing module A, and module listen to an event that is fired by module B, module A only depends on module B through the module B shared classes but not the implementations, so we need to fake firing the event and make the presenters from module A listen to them, for this we make a fake module in the test that will fake what module B is supposed to do in a specific scenario, so we use our test class as a fake module.

Knowing that a domino-mvp application is a collection of module being configured at the startup of the application in the test you dont need to configure or run all the modules, you can in the test create a small domino-mvp application and configure the module being tested only.

For example for the above graph, if we are testing module A then we can simulate a small domino-mvp application that only use and configure only two modules, module A which is being tested and the Test itself as the fake module.

Sample :
Assuming we have a module named `Sample` the minimum test setup would look like this : 
```java
@ClientModule(name = "TestSample")
public class SampleClientModuleTest {

    @Before
    public void setUp() {
        DominoTestClient.useModules(new SampleModuleConfiguration(), new TestSampleModuleConfiguration())
                .start();
    }
}
```

so this is a simple test case that is also made into a domino-mvp module, and in the setup we initialize and simulate a domino-mvp application `DominoTestClient` then we tell the module to only configure and use the sample module and the test module, then we start the client.

once the client is started, any start up task define in the used module will be executed as if we are running an actual domino-mvp application.

Running the simulation client like this is not really useful, what need in the test is to make sure that presenters are behaving as expected, for example we need to test if a presenter will be activated when a history token is updated, or test if the presenter is making the right call to the view, or even if the presenter is requesting data from the server..etc.

#### Spying on presenters

To do this we need to have access to the presenter under test, the `DominoTestClient` has features that allow us to access presenter or even replace the presenter implementation with one that serves the test like spies, spies allows us to have access to the presenter state in the tests without actually exposing it in the production code, in order to use a presenter spy we extend a presenter then we override the methods as needed, but since the domino-mvp will auto pick the original presenter in the default configuration we need to replace that with the spy implementation, the below code is one way to replace a presenter with a spy : 

assume we have the following presenter proxy 

```java
@PresenterProxy
@AutoRoute(token = "sample")
@Slot(DOCUMENT_BODY)
@AutoReveal
@OnStateChanged(SampleEvent.class)
public class SampleProxy extends ViewBaseClientPresenter<SampleView> {

    private static final Logger LOGGER = LoggerFactory.getLogger(SampleProxy.class);

    @OnInit
    public void onSampleInit(){
        LOGGER.info("Sample initialized");
    }

    @OnReveal
    public void onSampleRevealed() {
        LOGGER.info("Sample view revealed");
    }
}
```

we can create a spy like this 

```java
public class SamplePresenterSpy extends SampleProxy_Presenter{

}
```

it is simply a class that exist in the test only and extends the generated presenter from the proxy.

now in the test we need to replace the original presenter with the spy, to do this we change the test to something like this

```java
@ClientModule(name = "TestSample")
public class SampleClientModuleTest {
    
    private SamplePresenterSpy presenterSpy;

    @Before
    public void setUp() {
        DominoTestClient.useModules(new SampleModuleConfiguration(), new TestSampleModuleConfiguration())
                .onClientStarted(clientContext -> {
                    SampleProxy_Presenter_Config SampleProxy_presenter_config = new SampleProxy_Presenter_Config();
                    SampleProxy_presenter_config.setPresenterSupplier(new ViewablePresenterSupplier<>(false, () -> {
                        presenterSpy = new SamplePresenterSpy();
                        return presenterSpy;
                    }));
                })
                .start();
    }
}
```

what this does is to override the module configuration to create an instance of the spy instead of the original presenter when we ask for a new instance, and we assign the spy instance to a field.

Now we have an access to the spy we can start stealing the state of the the presenter without exposing it in the production presenter class, but a presenter will not be created unless a routing happens that activate it, so we need to change the history state and check if our presenter will be activated.

In order to simulate a url change the test client comes with some useful api to produce events that simulate what happens in the production mode, these APIs can be access through an instance of a `ClientContext`, this instance will be created when the `DominoTestClient` configure the modules, to obtain the `ClientContext` instance we need to get it from the `DominoTestClient` by using its `onClientStarted` like this : 

```java
DominoTestClient.useModules(new SampleModuleConfiguration(), new TestSampleModuleConfiguration())
.onClientStarted(clientContext -> {
    this.clientContext = clientContext;
    SampleProxy_Presenter_Config SampleProxy_presenter_config = new SampleProxy_Presenter_Config();
    SampleProxy_presenter_config.setPresenterSupplier(new ViewablePresenterSupplier<>(false, () -> {
        presenterSpy = new SamplePresenterSpy();
        return presenterSpy;
    }));
.start();
```
we pass a handler and when the context is ready we assign it to a field.

Our presenter listen for `sample` token, so when the token `sample` is presented in the url the presenter should be activated, so lets write a test to check if the presenter will be activated if fire this token:

```java
@Test
public void when_token_sample_presented_then_sample_presenter_should_be_activated(){
    clientContext.history().fireState("sample");
    Assert.assertTrue(presenterSpy.isActivated());
}
```
lets now write a test to confirm that a specific method in the presenter is called, for example in the SampleProxy the method `onSampleRevealed` should be called.

first we will override the method in the spy : 
```java

public class SamplePresenterSpy extends SampleProxy_Presenter{

    private boolean onSampleRevealedCalled = false;

    @Override
    public void onSampleRevealed() {
        super.onSampleRevealed();
        this.onSampleRevealedCalled = true;
    }

    public boolean isOnSampleRevealedCalled() {
        return onSampleRevealedCalled;
    }
}
```
now we add a new assertion to our test

```java
@Test
public void when_token_sample_presented_then_sample_presenter_should_be_activated(){
    clientContext.history().fireState("sample");
    Assert.assertTrue(presenterSpy.isActivated());
    Assert.assertTrue(presenterSpy.isOnSampleRevealedCalled());
}
```
#### Faking views

While testing presenter we may not need to worry about how things render on the dom, so we can skip view implementation testing and fake our views, we also know that by default the front-end module has no dependency on the front-end-ui modules, so in a multi module we dont even have the view implementation.

In the same way we replaced a presenter with a presenter spy we can replace a view with a fake view, and since we made our test as domino-mvp module then we can just create a class in the test that implements the view interface and add the `@UiView` on it, also we need to make the fake view extends the `FakeView` class which will create a fake root element for testing.

Sample fake view

```java
@UiView(presentable= SampleProxy.class)
public class FakeSampleView extends FakeView implements SampleView {

    private FakeElement root;

    @Override
    protected void init(FakeElement root) {
        this.root = root;
    }
}
```
Views by default will follow the life cycle of a presenter, so we can create new instance of the view directly but we need to obtain the instance from the presenter, we can achieve this using the presenter spy as we expose the view using a getter method that casts the view to our fake view implementation.

the spy could look like this :
```java
public class SamplePresenterSpy extends SampleProxy_Presenter {

    private boolean onSampleRevealedCalled = false;

    @Override
    public void onSampleRevealed() {
        super.onSampleRevealed();
        this.onSampleRevealedCalled = true;
    }

    public boolean isOnSampleRevealedCalled() {
        return onSampleRevealedCalled;
    }

    public FakeSampleView getView() {
        return (FakeSampleView) view;
    }
}
```
we can for example write a test like this
```java
    @Test
    public void when_token_sample_presented_then_sample_presenter_should_be_activated(){
        clientContext.history().fireState("sample");
        Assert.assertTrue(presenterSpy.isActivated());
        Assert.assertTrue(presenterSpy.isOnSampleRevealedCalled());
        Assert.assertNotNull(presenterSpy.getView());
    }
```
#### Async testing

While building web application we most likely will use some async calls in the code, but this introduce some complexity in the tests, for that domino-mvp tries to simplify this using what vertx offers in regards of async testing.

For example if you want to test a method in your presenter that is making a rest request, if you try to test it normally then the test execution will be completed before the response returns from the server, so you will have two options, first one is to use a sleep for n seconds till the response is returned or to make your test async and complete it right after the response is returned.

Using vertx we can run the test with a VertxTestRunner, which allow us to create an `Async` instance that will block the test until we call `async.complete()` 

to use this you can define a test rule in the test class like this

```java
@RunWith(VertxTestRunner.class)
```

then you can write a test like this
```java
    @Test
    public void testAsyncCall(TestContext testContext){
        Async async = testContext.async();
        presenterSpy.doSomeAsyncCall(()->{
            async.complete();
        });
    }
```

fortunately if you are using the rest mechanism in domino-mvp to do rest request you wont need this since the waiting for the response is handled by default from the DominoTestClient.

#### Testing rest requests

If you are using the default vertx backend of a domino-mvp application, then when you run a test you will be actually running an actual http server, which you wont need to fake your rest requests, but you will need to add backend modules that has the rest end points as a test dependency to your frontend module being tested, otherwise domino-mvp still allows you to fake the requests like the following:

```java
    @Test
    public void testAsyncCall(TestContext testContext){
        clientContext.forRequest(SampleServiceFactory.SampleService_request.class.getName())
                .returnResponse(new SampleResponse());

        //now when such request is sent it will be faked
    }
```

### The declarative way

We also can use declarative test configuration to make writing tests easier with domino-mvp, domino-mvp has a set of annotations for testing that allow us to easily configure a test class and bind presenters spies and fake views.

In order to use the declarative test configuration we should use the `DominoTestRunner` and our tests should extends `DominoTestCase`, the `DominoTestRunner` extends `VertxTestRunner` to enable async testing without too much effort.

Also in order to auto bind presenters spies and fake views we need to annotate the class with `TestConfig` in which we will list all production modules, when we add this annotation if the test class is already annotated as `ClientModule` it will be auto added to the modules list and no need to define it in the `TestConfig` annotation, if we have other test modules we can include optionally include them by name using `TestModules` annotation.

In order to bind a presenter spy in the test we can use `@PresenterSpy` annotation specifying The presenter or presenter proxy that should be replaced, for the fake view we use `@FakeView` and also specify the presenter or presenter proxy of the view to be replaced.

To execute some code before the client is started we use `@OnBeforeClientStart` on a public method, the method can have no parameters, or can have one or both of `ClientContext` from domino and `TestContext` from vertx.

We can use the same to execute code after the test client is started using `@OnClientStarted`.

Another nice option is that with declarative test we can control when the test client should start for individual tests, the default will auto start the test client for all tests unless specified not to do so for a specific test, for this we use `@AutoStart` passing a boolean value, also using this annotation we can specify what config file to be used for the test, by default will use `config.json`.

if we want to start a server with the tests we can use `@StartServer` passing boolean value.

Sample Test class : 

```java
@RunWith(DominoTestRunner.class)
@ClientModule(name = "TestDemo")
@TestConfig(modules = {DemoModuleConfiguration.class})
public class DemoClientModuleTest extends DominoTestCase {

    @PresenterSpy(DemoProxy.class)
    DemoPresenterSpy presenterSpy;

    @FakeView(DemoProxy.class)
    FakeDemoView fakeView;

    public DemoClientModuleTest() {
        super(new DemoClientModuleTest_Config());
    }

    @OnBeforeClientStart
    public void mockRequest(ClientContext clientContext) {
        clientContext.forRequest(DemoServiceFactory.DemoService_request.class)
                .returnResponse(new DemoResponse("Server message"));
    }

    @OnClientStarted
    public void doSomeThingAfterStartup(ClientContext clientContext, TestContext testContext) {
        //do something here
    }

    @Test
    public void givenDemoModule_whenRoutingToDemo_thenShouldDemoProxy_PresenterShouldBeActivated() {
        clientContext.history().fireState("demo");
        assertThat(presenterSpy.isActivated()).isTrue();
    }

    @Test
    @StartServer(true)
    public void givenDemoClientModule_whenDemoServerRequestIsSent_thenServerMessageShouldBeReceived(TestContext testContext) {
        testClient.start(() -> {
            DemoServiceFactory.INSTANCE.request(new DemoRequest("client message"))
                    .onSuccess(response -> assertThat(response.getServerMessage()).isEqualTo("Server message"))
                    .onFailed(failedResponse -> fail(failedResponse.getThrowable().getMessage()))
                    .send();
        });
    }
}
```



 




