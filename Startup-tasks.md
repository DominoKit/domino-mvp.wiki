# Startup tasks

A domino-mvp module can register any number of startup tasks, a startup task will be executed after all domino-mvp modules are configured and right before firing the main event, the event is automatically fired by the domino-mvp framework once every thing is set up and all startup tasks are executed, think of this event as your application entry point.

Sample startup task

```java
@StartupTask
public class SampleTask implements ClientStartupTask {
  @Override
  public void execute() {
    //do some initialization here
  }
}
```
To create a startup task you need to implement the `ClientStartupTask` and annotate the class with `@StartupTask`

Some times we might need to do some async work inside a startup task, like doing a REST request to the server to fetch some data, in this case you might be interested in blocking firing of the main domino event until the data request is succeeded and data is processed in this case you can create an Async startup task.

Sample Async startup task

```java 
@StartupTask
public class SampleAsyncStartUpTask extends AsyncClientStartupTask<SomeObject> {

    @Override
    public void execute() {
        callTheServer
                .onSuccess(response -> {
                    complete(someObjectInstance);
                })
                .onFailed(err -> {
                    LOGGER.error("failed to load labels : ", err);
                    complete(someObjectInstance);
                })
    }

    @Override
    public int order() {
        return 1;
    }
}
```
the difference here is that you extends the `AsyncClientStartupTask` witha generic type instead of implementing `ClientStartupTask`, once you reach a state where the task is considered completed you call `complete` passing an instance of the generic type.

if the call to `complete` didnt happen the app will be blocked forever ..so make sure for async tasks to always call `complete`.

also in case of async tasks have dependency on each other you can specify order for the task, tasks of the same order will be executed before tasks with a greater order.
