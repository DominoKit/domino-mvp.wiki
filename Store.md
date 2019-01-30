### Store

Stores allows parts if the application to share data with other parts of the application, use the `StoreRegistry` to register a new `Store<T>` other parts of the system can try to access the store directly or register a consumer for the store, also once the store instance is retrieved, the consumer can try to directly read the data or register a consumer to consume the data when it is ready. removing of store listeners or data listeners in the store is the job of the class that register them, they will no be automatically removed.

Sample : 

in presenter A 

```java
StoreRegistry.INSTANCE.registerStore("user",new Store<>(user));
```

in presenter B

```java
StoreRegistry.INSTANCE.consumeStore("user", userStore -> userStore.consumeData(user -> {
    //do something with the user instance}
        }
     ));
```