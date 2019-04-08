# Controllers

Controllers are how domino-mvp handles rest requests in the server, controllers lives in the `{modul-name}-backend` sub-module of a domino-module, the controller uses `jax-rs` annotations to define the request mapping.

the execution of the controller can be Synchronouse/Asynchronous.

Sample : 

```java

@Path("service/library")
public class LibraryController {

    @Path("movies")
    @GET
    @Produces({MediaType.APPLICATION_JSON})
    public List<Movies> list() {
        List<Movies> movies = ...// fetch the movies
        return movies;
    }

    @Path("movies/{movieName}")
    @GET
    @Produces({MediaType.APPLICATION_JSON})
    public void findByName(@Suspended final AsyncResponse asyncResponse, @PathParam("movieName") String movieName) {
        Movie movie = ... //find the movie by name.
        asyncResponse.resume(movie);
    }

    @Path("movies/{movieName}")
    @DELETE
    @Produces({MediaType.APPLICATION_JSON})
    public void delete(@PathParam("movieName") String movieName) {
        //delete movie by name
    }

    @Path("movies")
    @PUT
    @Consumes(MediaType.APPLICATION_JSON)
    public void update(Movie movie) {
        //save the movie.
    }
}
```

Other than the `AsyncResponse` or the path parameters you can also inject a `ResourceContext` in the method parameters like this `@Context ResourceContext resourceContext` the resource context has some useful class and utilities.

> We are not limiting server handling of requests to vertx but you can have what ever implementation you need as long as you do the proper mapping of requests.