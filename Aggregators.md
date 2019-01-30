### Aggregators

While working with domino-mvp we will be dealing with events, rest requests, Stores and many other of Async like style of tasks. and some times we find ourselves needs to coordinate between these tasks and want to execute some code only when a set of such task are executed and ready. for example we might want to wait for an event to happen and some data to be received from the service and both happens asynchronously, `Aggregators` will allow you to register a handler that will only be executed when a set of tasks are completed. we can define aggregators in a declarative easy way by annotating a method with `@Aggregator` and pass what ever parameters we expect. then we use the generated aggregator to mark the tasks completion, when we mark all tasks as completed the method will be called. for example if we want to check if the user selects a movie that have been suggested to him before, we will need the user to select a movie, and we need to load his suggestions, but the suggestions can be loaded before the user selects a movie, so he can select a movie before or after the loading is completed, then we can wait for both tasks to be completed.

Sample : 

```java
protected SuggestionsAggregate suggestionsAggregate;

public void loadSuggestions(){
    MoviesServiceFactory.INSTANCE.suggestedMovies()
            .onSuccess(response -> {
                suggestionsAggregate.completeSuggestions(Arrays.asList(response.getItems()));
            })
            .send();
}

@ListenTo(event = MovieSelectedEven.class)
public void onMovieSelected(MovieContext context) {
    suggestionsAggregate.completeSelectedMovie(context.getMovie());
}

@Aggregate(name = "SuggestionsAggregate")
public void highlightMovies(List<Movie> suggestions, Movie selectedMovie) {
    //check if the selected movie is in the suggestions list.
}
```
in presenter the instance of the aggregator will be automatically initialized. the `highlightMovies` method will be automatically called when we mark all the tasks as completed.

> This a simple mechanism invented in domino-mvp for its simplicity, it does not need an extra library and works as expected, but in the case something with more features is needed and if we need to play with thread safe manner then could use java `Future` or `rx-java` - there is an [rxgwt](https://github.com/intendia-oss/rxgwt) an implementation of rx-java for gwt -

 