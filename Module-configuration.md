### Module configurattogotherion

Domino-mvp depends on the maven multi-module mechanism to split large application into smaller units. but also introduce a simple way to register those modules as units into the main application.

the technique uses the the gwt entry points and an auto generated configuration class that bind things together.

when an entry point runs it asks the `ModuleConfigurator` to configure the module passing the an instance of the generated configuration.

to generate the configuration annotate the the EntryPoint or any class with `@ClientModule("SomeNamePrefix")`

Sample : 

**Generated configration**

```java
public class PageAModuleConfiguration implements ModuleConfiguration {
  @Override
  public void registerPresenters() {
    PageAProxy_Presenter_Config pageAProxy_Presenter_Config = new PageAProxy_Presenter_Config();
    pageAProxy_Presenter_Config.setPresenterSupplier(new ViewablePresenterSupplier<PageAProxy_Presenter, 
        PageAView>(false, ()-> new PageAProxy_Presenter()));
  }

  @Override
  public void registerViews() {
    PageAProxy_Presenter_Config pageAProxy_Presenter_Config = new PageAProxy_Presenter_Config();
    pageAProxy_Presenter_Config.setViewSupplier(PageAViewImpl::new);
  }

  @Override
  public void registerInitialTasks(InitialTaskRegistry registry) {
    registry.registerInitialTask(new PageAProxy_PresenterHistoryListenerTask());
  }
}
```

Then call it in the EntryPoint 

**Entry point**

```java
@ClientModule(name="PageA")
public class PageAClientModule implements EntryPoint {

	private static final Logger LOGGER = LoggerFactory.getLogger(PageAClientModule.class);

	public void onModuleLoad() {
		LOGGER.info("Initializing PageA frontend module ...");
		new ModuleConfigurator().configureModule(new PageAModuleConfiguration());
	}
}
```

now by just adding the sub-module as a dependency to the `{app-name}-frontend` module we end up with the entry point executed at runtime and the module get configured.

The domino-mvp framework will make sure to configure all modules before start executing ans task.
