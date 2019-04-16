### Income deductions

In this part of the tutorial we will expose a new slot in the new income screen, we will reveal the list to add and delete deduction on an income in this slot, the deduction proxy will fire events when ever a deduction is added or removed, the new income proxy will listen to these events and populate a list for the income we are going to create, this proxy will only be activate when the new income proxy is active.

* First we will expose a new slot in the `NewIncomeViewImpl` : 
```java
@UiView(presentable = NewIncomeProxy.class)
public class NewIncomeViewImpl extends BaseElementView<HTMLDivElement> implements NewIncomeView {

    private TextBox titleBox;
    private BigDecimalBox amountBox;
    private FloatBox taxBox;
    private Select<Schecule> scheduleSelect;
    private Income income;
    private NewIncomeUiHandlers uiHandlers;

    private HTMLDivElement deductionsContainer = div().asElement();

    private FieldsGrouping fieldsGrouping = FieldsGrouping.create();

    @Override
    protected void init(HTMLDivElement root) {

        ...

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
                                .appendChild(Column.span6()
                                        .appendChild(Row.create()
                                                .appendChild(Column.span12().appendChild(titleBox))
                                        )
                                        .appendChild(Row.create()
                                                .appendChild(Column.span12().appendChild(amountBox))
                                        )
                                        .appendChild(Row.create()
                                                .appendChild(Column.span12().appendChild(taxBox))
                                        )
                                        .appendChild(Row.create()
                                                .appendChild(Column.span12().appendChild(scheduleSelect))
                                        ))
                                .appendChild(Column.span6()
                                        .appendChild(deductionsContainer))
                        )

                );
    }

    @Override
    public SlotsEntries getSlots() {
        return SlotsEntries.create()
                .add("deductions", SingleElementSlot.of(deductionsContainer));
    }

 ...
}
```

* In the `income-frontend` module add a new proxy for deductions : 
```java
@PresenterProxy
@AutoRoute(token = "new-income")
@AutoReveal
@Slot("deductions")
@DependsOn(@EventsGroup({NewIncomeEvent.class}))
public class DeductionProxy extends ViewBaseClientPresenter<DeductionView> {

}
```
The proxy will be activated when a `new-income` token is presented in the url, but will also wait for the `NewIncomeEvent` to be fired so that the new income is revealed before we reveal the deductions view.

* Add a new interface for the deduction view : 
```java
public interface DeductionView extends ContentView, HasUiHandlers<DeductionView.DeductionsUiHandlers> {

    void onDeductionAdded(Deduction deduction);
    void onDeductionRemoved(Deduction deduction);

    interface DeductionsUiHandlers extends UiHandlers {
        void onAddDeduction(String description, BigDecimal amount);
        void onRemoveDeduction(Deduction deduction);
    }
}
```

the interface will have `onDeductionAdded` and `onDeductionRemoved` to update the data table based on these methods calls, and will have a ui handler that defines the actions for the add deduction button and remove deduction button.

* In the `income-frontend-ui` module add an implementation for the `DeductionView` : 
```java
@UiView(presentable = DeductionProxy.class)
public class DeductionViewImpl extends BaseElementView<HTMLDivElement> implements DeductionView {

    private DeductionsUiHandlers uiHandlers;

    private TextBox descriptionBox;
    private BigDecimalBox amountBox;

    private FieldsGrouping fieldsGrouping = FieldsGrouping.create();
    private LocalListDataStore<Deduction> dataStore;
    private DataTable<Deduction> dataTable;

    @Override
    protected void init(HTMLDivElement root) {

        descriptionBox = TextBox.create("Description")
                .setRequired(true)
                .setAutoValidation(true)
                .groupBy(fieldsGrouping)
                .setPlaceholder("Description");

        amountBox = BigDecimalBox.create("Amount")
                .setRequired(true)
                .setAutoValidation(true)
                .groupBy(fieldsGrouping)
                .setPlaceholder("Description")
                .value(BigDecimal.ZERO);

        TableConfig<Deduction> tableConfig = new TableConfig<>();
        tableConfig
                .addColumn(ColumnConfig.<Deduction>create("description", "Description")
                        .setCellRenderer(cellInfo -> TextNode.of(cellInfo.getRecord().getDescription())))
                .addColumn(ColumnConfig.<Deduction>create("amount", "Amount")
                        .setCellRenderer(cellInfo -> TextNode.of(cellInfo.getRecord().getAmount().toString())))
                .addColumn(ColumnConfig.<Deduction>create("actions", "Actions")
                        .setCellRenderer(cellInfo -> Icons.ALL.delete()
                                .clickable()
                                .addClickListener(evt -> uiHandlers.onRemoveDeduction(cellInfo.getRecord())).asElement()));

        dataStore = new LocalListDataStore<>();

        dataTable = new DataTable<>(tableConfig, dataStore);


        DominoElement.of(root)
                .appendChild(Row.create()
                        .appendChild(Column.span4().appendChild(descriptionBox))
                        .appendChild(Column.span4().appendChild(amountBox))
                        .appendChild(Column.span4().appendChild(Button.createPrimary("Add")
                                .addClickListener(evt -> {
                                    if (fieldsGrouping.validate().isValid()) {
                                        uiHandlers.onAddDeduction(descriptionBox.getValue(), amountBox.getValue());
                                    }
                                })))
                )
                .appendChild(Row.create()
                        .appendChild(Column.span12().appendChild(dataTable)
                        )
                );
    }

    @Override
    public HTMLDivElement createRoot() {
        return div().asElement();
    }

    @Override
    public void onDeductionAdded(Deduction deduction) {
        dataStore.addRecord(deduction);
        descriptionBox.clear();
        amountBox.setValue(BigDecimal.ZERO);
        descriptionBox.focus();
        descriptionBox.clearInvalid();
    }

    @Override
    public void onDeductionRemoved(Deduction deduction) {
        dataStore.removeRecord(deduction);
    }

    @Override
    public void setUiHandlers(DeductionsUiHandlers uiHandlers) {
        this.uiHandlers = uiHandlers;
    }
}
```

The implementation is simple, the view will show a description and amount field with an add button, when we click the add button it will call the `onAddDeduction` method from the ui handlers, and when the method `onDeductioAdded` method is called it will update the data table, and when the delete button is called it will call the ui handler `onRemoveDeduction` and then when the view method `onDeductionRemoved` is called it will again update the data table.

* In the `income-shared` module add the following classes for the `AddDeductionEvent` and `RemoveDeductionEvent` that both uses a context that takes a deduction argument.

```java
public class DeductionEventContext implements EventContext {
    private final Deduction deduction;

    public DeductionEventContext(Deduction deduction) {
        this.deduction = deduction;
    }

    public Deduction getDeduction() {
        return deduction;
    }
}
```

```java
public class AddDedcutionEvent implements DominoEvent<DeductionEventContext> {

    private final DeductionEventContext context;

    public AddDedcutionEvent(Deduction deduction) {
        this.context = new DeductionEventContext(deduction);
    }

    @Override
    public DeductionEventContext context() {
        return context;
    }
}
```

```java
public class RemoveDeductionEvent implements DominoEvent<DeductionEventContext> {

    private final DeductionEventContext context;

    public RemoveDeductionEvent(Deduction deduction) {
        this.context = new DeductionEventContext(deduction);
    }

    @Override
    public DeductionEventContext context() {
        return context;
    }
}
```
* Make the `DeductionProxy` implements the `DeductionUiHandlers` to fire the correspondent event then call the view to update the data table

```java
@PresenterProxy
@AutoRoute(token = "new-income")
@AutoReveal
@Slot("deductions")
@DependsOn(@EventsGroup({NewIncomeEvent.class}))
public class DeductionProxy extends ViewBaseClientPresenter<DeductionView> implements DeductionView.DeductionsUiHandlers {

    @Override
    public void onAddDeduction(String description, BigDecimal amount) {
        Deduction deduction = new Deduction(description, amount);
        fireEvent(AddDedcutionEvent.class, new AddDedcutionEvent(deduction));
        view.onDeductionAdded(deduction);

    }

    @Override
    public void onRemoveDeduction(Deduction deduction) {
        fireEvent(RemoveDeductionEvent.class, new RemoveDeductionEvent(deduction));
        view.onDeductionRemoved(deduction);
    }
}
```
* Now we edit the `NewIncomeProxy` to listen to those events and manipulate a list of deductions to be used when we create the income.

```java
@PresenterProxy
@AutoRoute(token = "new-income")
@AutoReveal
@Slot("content")
@DependsOn(@EventsGroup(LayoutEvent.class))
@OnStateChanged(NewIncomeEvent.class)
public class NewIncomeProxy extends ViewBaseClientPresenter<NewIncomeView> implements NewIncomeView.NewIncomeUiHandlers {

    private static final Logger LOGGER = LoggerFactory.getLogger(NewIncomeProxy.class);

    private List<Deduction> deductions = new ArrayList<>();

    @OnReveal
    public void editNewIncome() {
        view.edit(new Income());
    }

    @Override
    public void onSaveIncome() {
        if (view.isValid()) {
            Income income = view.save();
            income.setDeductions(deductions);
            IncomeServiceFactory.INSTANCE
                    .create(income)
                    .onSuccess(response -> {
                        history().fireState("income");
                    })
                    .onFailed(failedResponse -> LOGGER.error("Could not create new income"))
                    .send();
        }
    }

    @ListenTo(event = AddDedcutionEvent.class)
    public void onAddDeduction(DeductionEventContext context){
        deductions.add(context.getDeduction());
    }

    @ListenTo(event = RemoveDeductionEvent.class)
    public void onRemoveDeduction(DeductionEventContext context){
        deductions.remove(context.getDeduction());
    }

    @Override
    public void onCancel() {
        history().fireState("income");
    }
}
``` 

With this we complete the implementation of adding deductions while creating a new income.