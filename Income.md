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

* Delete the `onIncomeInit` and `onIncomeRevealed` methods, we dont need them right now.

the proxy should look like this
```java
@PresenterProxy
@AutoRoute(token = "income")
@Slot("content")
@AutoReveal
@OnStateChanged(IncomeEvent.class)
@DependsOn(@EventsGroup(LayoutEvent.class))
public class IncomeProxy extends ViewBaseClientPresenter<IncomeView> {

    private static final Logger LOGGER = LoggerFactory.getLogger(IncomeProxy.class);
    
}
```
* In the `income-shared` create the `Income`, `Deduction` bean and the `Schecule` enum like the following
```java
@JSONMapper
public class Income {

    private String title;
    private BigDecimal amount;
    private float tax;
    private List<Deduction> deductions;
    private Schecule schedule;
    private BigDecimal remaining;
    private BigDecimal spent;

    public Income() {
    }

    public Income(String title, BigDecimal amount, float tax, List<Deduction> deductions, Schecule schedule) {
        this.title = title;
        this.amount = amount;
        this.tax = tax;
        this.deductions = deductions;
        this.schedule = schedule;
        this.remaining = amount;
        this.spent = BigDecimal.ZERO;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public BigDecimal getAmount() {
        return amount;
    }

    public void setAmount(BigDecimal amount) {
        this.amount = amount;
    }

    public float getTax() {
        return tax;
    }

    public void setTax(float tax) {
        this.tax = tax;
    }

    public List<Deduction> getDeductions() {
        return deductions;
    }

    public void setDeductions(List<Deduction> deductions) {
        this.deductions = deductions;
    }

    public Schecule getSchedule() {
        return schedule;
    }

    public void setSchedule(Schecule schedule) {
        this.schedule = schedule;
    }

    public BigDecimal getRemaining() {
        return remaining;
    }

    public void setRemaining(BigDecimal remaining) {
        this.remaining = remaining;
    }

    public BigDecimal getSpent() {
        return spent;
    }

    public void setSpent(BigDecimal spent) {
        this.spent = spent;
    }
}
```

```java
public class Deduction {

    private String description;
    private BigDecimal amount;

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public BigDecimal getAmount() {
        return amount;
    }

    public void setAmount(BigDecimal amount) {
        this.amount = amount;
    }
}
```

```java
public enum Schecule {
    yearly, monthly, weekly, once
}
```

* Open the `IncomeViewImpl` and change the generated code to the following : 

```java
@UiView(presentable = IncomeProxy.class)
public class IncomeViewImpl extends BaseElementView<HTMLDivElement> implements IncomeView {

    private LocalListDataStore<Income> dataStore;

    @Override
    public void init(HTMLDivElement root) {

        TableConfig<Income> tableConfig = new TableConfig<Income>()
                .addColumn(ColumnConfig.<Income>create("title", "Title")
                        .setCellRenderer(cellInfo -> TextNode.of(cellInfo.getRecord().getTitle())))

                .addColumn(ColumnConfig.<Income>create("amount", "Amount")
                        .setCellRenderer(cellInfo -> TextNode.of(cellInfo.getRecord().getAmount().toString())))

                .addColumn(ColumnConfig.<Income>create("tax", "Tax")
                        .setCellRenderer(cellInfo -> TextNode.of((cellInfo.getRecord().getTax() * 100) + "%")))

                .addColumn(ColumnConfig.<Income>create("deductions", "Total deduction")
                        .setCellRenderer(cellInfo -> {
                            double[] sum = new double[1];
                            List<Deduction> deductions = cellInfo.getRecord().getDeductions();
                            deductions.forEach(deduction -> sum[0] += deduction.getAmount().doubleValue());
                            return TextNode.of(sum[0] + "");

                        }))

                .addColumn(ColumnConfig.<Income>create("schedule", "Schedule")
                        .setCellRenderer(cellInfo -> TextNode.of(cellInfo.getRecord().getSchedule().toString())))

                .addColumn(ColumnConfig.<Income>create("spent", "Spent")
                        .setCellRenderer(cellInfo -> TextNode.of(cellInfo.getRecord().getSpent().toString())))

                .addColumn(ColumnConfig.<Income>create("remaining", "Remaining")
                        .setCellRenderer(cellInfo -> TextNode.of(cellInfo.getRecord().getRemaining().toString())));

        dataStore = new LocalListDataStore<>();

        DataTable<Income> dataTable = new DataTable<>(tableConfig, dataStore);

        root.appendChild(Card.create("Incomes")
                .showHeader()
                .apply(card -> card.getHeaderBar()
                        .appendChild(Button.create(Icons.ALL.add()
                                .setColor(Color.WHITE))
                                .setButtonType(StyleType.PRIMARY)
                                .setContent("New income")))
                .appendChild(dataTable)
                .asElement());
    }

    @Override
    public HTMLDivElement createRoot() {
        return div().asElement();
    }
}
```
* In the `wallet-frontend` module pom file add the following dependencies
```
        <dependency>
            <groupId>org.dominokit.tutorials</groupId>
            <artifactId>income-frontend</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.dominokit.tutorials</groupId>
            <artifactId>income-frontend</artifactId>
            <version>1.0-SNAPSHOT</version>
            <classifier>sources</classifier>
        </dependency>
        <dependency>
            <groupId>org.dominokit.tutorials</groupId>
            <artifactId>income-frontend-ui</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.dominokit.tutorials</groupId>
            <artifactId>income-frontend-ui</artifactId>
            <version>1.0-SNAPSHOT</version>
            <classifier>sources</classifier>
        </dependency>
```

* In the `wallet-backend` module pom file add the following dependencies : 
```
        <dependency>
            <groupId>org.dominokit.tutorials</groupId>
            <artifactId>income-backend</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
```

* Rebuild the module, then run the application, and open the application in the browser, you should see something like this
![income-list](https://i.imgur.com/MA7V1uB.png)

Next we are going to implement the endpoint to list the incomes, we will create a very simple repository using a HashMap initialized with few records, and will expose it using a REST endpoint, we will call this endpoint to populate the incomes table with data.

* In the `income-backend` module create a repository class like the following : 

```java
public class IncomeMapRepository {

    public static final IncomeMapRepository INSTANCE = new IncomeMapRepository();
    private static final Map<String, Income> incomesMap = new HashMap<>();

    static {
        Income income1 = new Income("Salary", BigDecimal.valueOf(1000), 0.2f, new ArrayList<>(), Schecule.monthly);
        incomesMap.put(income1.getTitle(), income1);

        Income income2 = new Income("Shop", BigDecimal.valueOf(500), 0.1f, new ArrayList<>(), Schecule.weekly);
        incomesMap.put(income2.getTitle(), income2);
    }

    private IncomeMapRepository() {
    }

    public List<Income> listAll() {
        return new ArrayList<>(incomesMap.values());
    }
}
```

* Also in the `income-backend` module edit the `IncomeResource` class to add a `GET` method that lists all the incomes, like the following : 

```java
@Path("/service")
public class IncomeResource {

    @Path("income")
    @GET
    @Produces({MediaType.APPLICATION_JSON})
    public List<Income> loadIncomes() {
        return IncomeMapRepository.INSTANCE.listAll();
    }
}

> Notice that the controller or resource uses the `/service` as the a service, this is the default in domino-mvp, but it can be overriden.

* In `income-frontend` module edit the `IncomeService` interface and add a `GET` method to retrieve all incomes, like this : 

```java
@RequestFactory
public interface IncomeService {

    @Path("income")
    @GET
    Response<ArrayResponse<Income>> loadIncomes();
}
```
> Sometime you might notice that intellij is show a compilation error for some classes that are supposed to be generated, in this case make sure the generated-sources is included in the project sources, and to generate a single class after modifying some source use ctrl+f9

* In the `IncomeView` interface add a new method to set the incomes : 

```java
void setIncomes(List<Income> incomes);
```

*  Implement `setIncomes` in `IncomeViewImpl` : 
```java
    @Override
    public void setIncomes(List<Income> incomes) {
        dataStore.setData(incomes);
        dataStore.load();
    }
```

* In the `IncomeProxy` add a method to load the items from the server, and annotate it with `OnReveal`, the method will be called when we reveal the income view. like the following : 

```java
    @OnReveal
    public void loadIncomes() {
        IncomeServiceFactory.INSTANCE
                .loadIncomes()
                .onSuccess(response -> {
                    List<Income> incomes = response.asList();
                    view.setIncomes(incomes);
                })
                .onFailed(failedResponse -> {
                    LOGGER.error("Failed to load incomes", failedResponse.getThrowable());
                })
                .send();
    }
```

* Once done, rebuild and re-run the application, visit the income page, it should now look like this : 

![income-list2](https://i.imgur.com/dbFK83D.png)
