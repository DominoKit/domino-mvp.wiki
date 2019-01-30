# Handlers

Handlers are how domino-mvp handles rest requests in the server, handlers lives in the `{modul-name}-backend` sub-module of a domino-module, the handler should define a path for request mapping and will define the request and response of the rest request.

the execution of the handler can only be considered completed when the a variant of the `end` method is called from the `ExecutionContext` that is received in the handler as a parameter.

Sample : 

```java

@Handler("library/movies")
public class MovieListHandler implements RequestHandler<VoidRequest, Movie> {
    private static final Logger LOGGER= Logger.getLogger(MovieListHandler.class.getName());
    @Override
    public void handleRequest(ExecutionContext<VoidRequest, Movie> executionContext) {
        
        List<Movie> movies = ... // load movies from database
        executionContext.end(movies);
    }
}
```

from the execution context you can obtain a `RequestContext` and `ResponseContext` to manipulate the request and the response.

all handlers will be mapped to `service/`+ the path defined in the `@Handler` annotations.

we can also use variable parameters in the path. for example we can define the path as `@Handler("library/movies/:movieName")` and we can get the value of the movie name from the request context we obtain from the execution context.

> We are not limiting server handling of requests to vertx but you can have what ever implmentation you need as long as you do the proper mapping of requests.