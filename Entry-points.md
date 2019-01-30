### Entry points

Each back-end sub-module can have an entry point that will be executed at the startup of the application, we can any kind of initialization in entry points like injecting some implementations, or preparing repositories..etc.

By default entry points will be of a generic type of `VertxContext` the vertx context givs us access to some vertx API that we will not cover in this wiki.

Sample : 

```java
@AutoService(ServerAppEntryPoint.class)
public class MoviesEntryPoint implements ServerAppEntryPoint<VertxContext> {
    @Override
    public void onModulesLoaded(VertxContext context) {
        //do some initialization here
    }
}

notice how we annotate the entry point with `@AutoService(ServerAppEntryPpoint.class)` this because we use the java service loader to load these services and execute them.