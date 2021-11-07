We can add a startup task to our application by implementing `ClientStartupTask` and annotate the class with `@StartupTask`, then we add our task logic in the execute method, there is nothing special here, such task will be executed during our application bootstrap :

```java
@StartupTask
public class SampleTask implements ClientStartupTask {
  @Override
  public void execute() {
    //do some initialization here
  }
}
```