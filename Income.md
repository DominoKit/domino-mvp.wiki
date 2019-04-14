### Income

We will now implement the Income module, but this time we will use the multi module archetype since we need both frontend and backend modules.

#### Steps

* In the project root use run the following command : `./multi-module.sh income`.

* Tests are not within this tutorial scope so we are going to delete the test folders in both `income-frontend` and `income-frontend-ui` modules.

* The Income modules will show the view in the layout content panel, which means that the income module depends on the layout module. add the following dependency in the `income-frontend` module pom file 

```
        <dependency>
            <groupId>org.dominokit.tutorials</groupId>
            <artifactId>layout</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.dominokit.tutorials</groupId>
            <artifactId>layout</artifactId>
            <version>1.0-SNAPSHOT</version>
            <classifier>sources</classifier>
        </dependency>
```

* Open the `IncomeProxy` class, and change the value of the Slot annotation from `DOCUMENT_BODY` to `"content"`. -this is the name of the slot we defined in the layout-

* On the `IncomeProxy` add the following annotation : 
`@DependsOn(@EventsGroup(LayoutEvent.class))`

this annotation means that even when the routing to the income modules happens it will only be applied if the layout is already activated, since the income list will appear in the layout content panel, it needs to wait for the layout to be activated and attached to the DOM, so it make sense for the income module to wait for the layout to be activated.

