### New Income

In this part of the tutorial we will implement the screen to add a new income, this screen will show up when we click on new income button.

* In the `IncomeView` add a new Uihandlers interface and add a method to call the proxy when the new button is clicked.

```java
public interface IncomeView extends ContentView, HasUiHandlers<IncomeView.IncomeUiHandlers> {
    void setIncomes(List<Income> incomes);

    interface IncomeUiHandlers extends UiHandlers {
        void onNewIncomeRequest();
    }
}
```

* Implement `setUiHandlers` in `IncomeViewImpl`, and add a click listener on the new button to call the `onNewIncomeRequest` from the uiHandlers

```java
@UiView(presentable = IncomeProxy.class)
public class IncomeViewImpl extends BaseElementView<HTMLDivElement> implements IncomeView{

    private IncomeUiHandlers uiHandlers;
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
                                .setContent("New income")
                                .addClickListener(evt -> this.uiHandlers.onNewIncomeRequest())
                        ))
                .appendChild(dataTable)
                .asElement());
    }

    @Override
    public HTMLDivElement createRoot() {
        return div().asElement();
    }

    @Override
    public void setUiHandlers(IncomeUiHandlers uiHandlers) {
        this.uiHandlers = uiHandlers;
    }

    @Override
    public void setIncomes(List<Income> incomes) {
        dataStore.setData(incomes);
        dataStore.load();
    }
}
```
* Make `IncomeProxy` implements the `IncomeUiHandlers` interface to change the url to `new-income`
```java
@PresenterProxy
@AutoRoute(token = "income")
@Slot("content")
@AutoReveal
@OnStateChanged(IncomeEvent.class)
@DependsOn(@EventsGroup(LayoutEvent.class))
public class IncomeProxy extends ViewBaseClientPresenter<IncomeView> implements IncomeView.IncomeUiHandlers {

    private static final Logger LOGGER = LoggerFactory.getLogger(IncomeProxy.class);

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

    @Override
    public void onNewIncomeRequest() {
        history().fireState("new-income");
    }
}
```
* In the `income-frontend` module add a new proxy class for the new income screen

```java
@PresenterProxy
@AutoRoute(token = "new-income")
@AutoReveal
@Slot("content")
@DependsOn(@EventsGroup(LayoutEvent.class))
public class NewIncomeProxy extends ViewBaseClientPresenter<NewIncomeView> {
}
```
* Also in the `income-frontend` add a new view interface for the new income screen
```java
public interface NewIncomeView extends ContentView {
}
```
* In `income-frontend-ui` module add a view class that implements the `NewIcomeInterface`

```java
@UiView(presentable = NewIncomeProxy.class)
public class NewIncomeViewImpl extends BaseElementView<HTMLDivElement> implements NewIncomeView {

    @Override
    protected void init(HTMLDivElement root) {
        
    }

    @Override
    public HTMLDivElement createRoot() {
        return div().asElement();
    }
}
```
* In the `IncomeView` add `edit`, `save`, and `isValid` methods, and add a uiHandlers to handle save button click
```java
public interface NewIncomeView extends ContentView, HasUiHandlers<NewIncomeView.NewIncomeUiHandlers> {
    void edit(Income income);
    Income save();
    
    boolean isValid();

    interface NewIncomeUiHandlers extends UiHandlers{
        void onSaveIncome();
        void onCancel();
    }
}
```

* In the `IncomeViewImpl` implement the method and implement the new income form

```java
@UiView(presentable = NewIncomeProxy.class)
public class NewIncomeViewImpl extends BaseElementView<HTMLDivElement> implements NewIncomeView {

    private TextBox titleBox;
    private BigDecimalBox amountBox;
    private FloatBox taxBox;
    private Select<Schecule> scheduleSelect;
    private Income income;
    private NewIncomeUiHandlers uiHandlers;

    private FieldsGrouping fieldsGrouping = FieldsGrouping.create();

    @Override
    protected void init(HTMLDivElement root) {

        titleBox = TextBox.create("Title")
                .setRequired(true)
                .setAutoValidation(true)
                .groupBy(fieldsGrouping)
                .setPlaceholder("Title");

        amountBox = BigDecimalBox.create("Amount")
                .setRequired(true)
                .setAutoValidation(true)
                .groupBy(fieldsGrouping)
                .setPlaceholder("Amount");

        taxBox = FloatBox.create("Tax")
                .setRequired(true)
                .setAutoValidation(true)
                .setPattern("0.###")
                .addValidator(() -> {
                    if (taxBox.getValue() > 1 || taxBox.getValue() < 0) {
                        return ValidationResult.invalid("Value sould be between 0 and 1");
                    }
                    return ValidationResult.valid();
                })
                .groupBy(fieldsGrouping)
                .setPlaceholder("Tax");

        scheduleSelect = Select.<Schecule>create("Schedule")
                .setRequired(true)
                .setAutoValidation(true)
                .groupBy(fieldsGrouping)
                .appendChild(SelectOption.create(Schecule.yearly, "Yearly"))
                .appendChild(SelectOption.create(Schecule.monthly, "Monthly"))
                .appendChild(SelectOption.create(Schecule.weekly, "Weekly"))
                .appendChild(SelectOption.create(Schecule.once, "Once"));

        DominoElement.of(root)
                .appendChild(Card.create("New Income")
                        .showHeader()
                        .apply(card -> card.getHeaderBar()
                                .appendChild(Button.createPrimary(Icons.ALL.save())
                                        .setContent("Save")
                                        .addClickListener(evt -> uiHandlers.onSaveIncome()))
                                .appendChild(Button.create(Icons.ALL.cancel())
                                        .linkify()
                                        .setContent("Cancel")
                                        .addClickListener(evt -> uiHandlers.onCancel()))
                        )

                        .appendChild(Row.create()
                                .appendChild(Column.span6().appendChild(titleBox))
                        )
                        .appendChild(Row.create()
                                .appendChild(Column.span6().appendChild(amountBox))
                        )
                        .appendChild(Row.create()
                                .appendChild(Column.span6().appendChild(taxBox))
                        )
                        .appendChild(Row.create()
                                .appendChild(Column.span6().appendChild(scheduleSelect))
                        ));
    }

    @Override
    public void edit(Income income) {
        this.income = income;
    }

    @Override
    public Income save() {
        this.income.setAmount(amountBox.getValue());
        this.income.setTitle(titleBox.getValue());
        this.income.setTax(taxBox.getValue());
        this.income.setSchedule(scheduleSelect.getValue());
        this.income.setRemaining(amountBox.getValue());
        this.income.setSpent(BigDecimal.ZERO);

        return this.income;
    }

    @Override
    public boolean isValid() {
        return fieldsGrouping.validate().isValid();
    }

    @Override
    public void setUiHandlers(NewIncomeUiHandlers uiHandlers) {
        this.uiHandlers = uiHandlers;
    }

    @Override
    public HTMLDivElement createRoot() {
        return div().asElement();
    }
}
```

* Make `NewIncomeProxy` implements the `NewIncomeUiHandlers` to save the new income if the form is valid, and also when ever the view is revealed edit the view with a new income instance.

```java
@PresenterProxy
@AutoRoute(token = "new-income")
@AutoReveal
@Slot("content")
@DependsOn(@EventsGroup(LayoutEvent.class))
public class NewIncomeProxy extends ViewBaseClientPresenter<NewIncomeView> implements NewIncomeView.NewIncomeUiHandlers {

    private static final Logger LOGGER = LoggerFactory.getLogger(NewIncomeProxy.class);

    @OnReveal
    public void editNewIncome() {
        view.edit(new Income());
    }


    @Override
    public void onSaveIncome() {
        if (view.isValid()) {
            Income income = view.save();
        }
    }

    @Override
    public void onCancel() {
        history().fireState("income");
    }
}
```

* In the `IncomeService` add a method to call the create income end-point 
```java

@RequestFactory
public interface IncomeService {

    @Path("income")
    @GET
    Response<ArrayResponse<Income>> loadIncomes();

    @Path("income")
    @POST
    Response<VoidResponse> create(@RequestBody Income income);
}
```
* Update `onSaveIncome` method in `NewIncomeProxy` to call the end point, when the creation is success we show the income list.

```java
    @Override
    public void onSaveIncome() {
        if (view.isValid()) {
            Income income = view.save();
            IncomeServiceFactory.INSTANCE
                    .create(income)
                    .onSuccess(response -> {
                        history().fireState("income");
                    })
                    .onFailed(failedResponse -> LOGGER.error("Could not create new income"))
                    .send();
        }
    }
```

* In the `income-backend` module we add a new method to the `IncomeResource` for the create income end-point
```java
@Path("/service")
public class IncomeResource {

    @Path("income")
    @GET
    @Produces({MediaType.APPLICATION_JSON})
    public List<Income> loadIncomes() {
        return IncomeMapRepository.INSTANCE.listAll();
    }


    @Path("income")
    @POST
    @Produces({MediaType.APPLICATION_JSON})
    public void create(Income income) {
        IncomeMapRepository.INSTANCE.save(income);
    }
}
```

* Create the `save` method in the `IncomeMapRepository` 

```java
    public void save(Income income) {
        incomesMap.put(income.getTitle(), income);
    }
```

* Rebuild the module and re-run the application, open the application in the browser and click the new income button, you should see the following form

![new-income-form](https://i.imgur.com/h0ukfI0.png)

try to add a new income, also try the cancel button.