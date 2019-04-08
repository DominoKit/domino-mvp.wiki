### Rest requests

Domino-mvp has a default built-in mechanism to make REST calls to the server, the utility is built based on both `domino-jackson` for serialization/de-serialization of requests and responses, and `domino-rest` for sending the requests to the server.

domino-mvp provide a simple declarative way to define the server calls, you can create a service interface add `jax-rs` annotation and it will generate the calls for you, leaving to you the handling of success and failure of requests.

Sample service :

```java
@RequestFactory
public interface MoviesService {

    @Path("library/movies/:movieName")
    @GET
    Response<MovieResponse> getMovieByName(String movieName);

    @Path("library/movies")
    @GET
    Response<ArrayResponse<Movie>> listMovies();

    @Path("library/movies/:name")
    @PUT
    Response<VoidResponse> updateMovie(Movie movie);
}
```

the interface is annotated with `@RequestFactory` this will cause the generation of a factory class to create new requests instance based on the interface methods annotated with `@Path`, the path annotation defines what resource this request should be calling on the server, so this is a mapping to the server endpoints.

by default the request method is `GET`, the path value can have variable parameters, and those will be substituted from the request being sent to the server, you also can use primitives and wrapper types as method parameters that can be substituted in the path , if the method allows sending a body to the server also the request will be serialized and sent to the server as a request body, otherwise it will only be used to replace the path variable parameters.

You can define one method parameter to be the request body by annotation the parameter with `@RequestBody`, or annotating the request class itself with `@RequestBody` or `@JSONMapper`

the result of any method annotated with the `@Path` should be of type `Response` with a generic type that implements the marker interface `ResponseBean`, while the request should always implement the marker interface `RequestBean`, but also can implement both if we want to use the same class as response and request. both request and response should be annotated with `@JSONMapper` to generate to serializer/deserializer for each.

you can always leave the interface method parameters empty and the framework will by default use a predefined `VoidRequest` instance.

defining the response as a generic type of `ArrayResponse` will expect the result to be a JSON array, and it will result in receiving an array of your response bean.

When you dont expect a body in the response you can define the response of type `VoidReponse`.



Sample request and response : 

**Request**

```java
@JSONMapper
public class MovieRequest implements RequestBean {

    private String movieName;

    public MovieRequest() {
    }

    public MovieRequest(String movieName) {
        this.movieName = movieName;
    }

    public String getMovieName() {
        return movieName;
    }

    public void setMovieName(String movieName) {
        this.movieName = movieName;
    }
}
```

**Response**

```java
@JSONMapper
public class Movie implements ResponseBean, RequestBean {

    private String name;
    private int rating;
    private String bio;
    private String releaseDate;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getRating() {
        return rating;
    }

    public void setRating(int rating) {
        this.rating = rating;
    }

    public String getBio() {
        return bio;
    }

    public void setBio(String bio) {
        this.bio = bio;
    }

    public String getReleaseDate() {
        return releaseDate;
    }

    public void setReleaseDate(String releaseDate) {
        this.releaseDate = releaseDate;
    }
}

```

#### Using the servicename 

The generated factory class will have the interface name followed by `Factory` so for the sample above it will be `MoviesServiceFactory`, we will get and instance from this factory and use it to call our service.

Sample : 

```java
public void onMovieSelected(String movieName) {

    MoviesServiceFactory.INSTANCE.getMovieByName(new MovieRequest(movieName))
            .onSuccess(movie -> {
                LOGGER.info("movie loaded from server : " + movie.toString());
            })
            .onFailed(failedResponse -> {
                LOGGER.info("Failed to load movie : " + failedResponse.getStatusCode());
            })
            .send();

}
```

once the send is called the request will be sent to the server, and we can handle the results in the `onSuccess` and `onFailed` handlers.

#### Service Root

You can specify a root path for your services using the request factory annotation `@RequestFactory(serviceRoot = "library")`, this path will be automatically appended to all requests paths in this service and can be omitted from the `@Path` annotation. Sample

```java
@RequestFactory(serviceRoot = "library/")
public interface MoviesService {

    @Path(value = "movies/:movieName", method = "GET")
    Response<Movie> getMovieByName(MovieRequest request);

    @Path(value = "movies", method = "GET")
    Response<ArrayResponse<Movie>> listMovies();

    @Path(value = "movies/:name", method = "PUT")
    Response<VoidResponse> updateMovie(Movie movie);
}
```

By default all requests will be mapped to the predefined end-point `service`, for the example the above example requests will be mapped in the server if we are running on localhost:8080 to `http://localhost:8080/service/library/movies...`.

this default behavior can be customized using `DominoOptions`, you can obtain a `DominoOption` instance by calling `ClientApp.make().dominoOptions()`, once the obtained you can use these options to register a dynamic service root which allows different mapping for different request to different end-points even out side your application.

Sample : 

```java
ClientApp.make().dominoOptions()
        .addDynamicServiceRoot(DynamicServiceRoot
        .pathMatcher(path -> path.startsWith("library"))
        .serviceRoot(() -> "http://localhost:9090/cinema/"));
```

you can add this in a startup task and must be executed before making any request. then when we do our requests they paths of the requests will be matched with using the path matchers and the first matching service root will be used to execute the request, if no service root matches the request path it will fallback to the default behavior and use the `service` root.

you can add as many dynamic service roots as needed.