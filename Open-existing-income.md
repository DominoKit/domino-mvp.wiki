### Open existing income

In this part of the tutorial we will implement a details view for opening an existing income, the view will open the income in a read only mode, and will have a button to edit the income, the deduction read only mode will follow the income read only mode, which means the deductions will be read only when the income is read only and editable when the income is editable.

So far we have the `NewIncomeProxy` which reveals almost the same view for an income details and already listens for deductions events, so we are going to reuse that proxy with minimum duplicated code, so lets rename the class first to `IncomeItemProxy` and lets derive two other proxies from it one will listen for `new-income` token and the other will listen on `income/:title` token : 

* Edit the the proxy as the following :

```java
public abstract class IncomeItemProxy extends ViewBaseClientPresenter<IncomeItemView> implements IncomeItemView.NewIncomeUiHandlers {

    private static final Logger LOGGER = LoggerFactory.getLogger(IncomeItemProxy.class);
    protected List<Deduction> deductions;

    @PresenterProxy
    @AutoRoute(token = "new-income")
    @AutoReveal
    @Slot("content")
    @DependsOn(@EventsGroup(LayoutEvent.class))
    @OnStateChanged(NewIncomeEvent.class)
    public static class NewIncomeProxy extends IncomeItemProxy {

        @OnReveal
        public void editNewIncome() {
            view.edit(new Income());
            this.deductions = new ArrayList<>();
            view.setReadOnly(false);
        }
    }

    @PresenterProxy
    @AutoRoute(token = "income/:title")
    @AutoReveal
    @Slot("content")
    @DependsOn(@EventsGroup(LayoutEvent.class))
    @OnStateChanged(IncomeItemEvent.class)
    public static class IncomeDetailsProxy extends IncomeItemProxy {

        @PathParameter
        protected String title;

        @RoutingTokenFilter
        public static TokenFilter onRoutingFilter(String token) {
            return TokenFilter.startsWithPathFilter(token);
        }

        @OnReveal
        public void loadIncome() {
            IncomeServiceFactory.INSTANCE
                    .getIncome(title)
                    .onSuccess(income -> {
                        view.edit(income);
                        deductions = income.getDeductions();
                        view.setReadOnly(true);
                    })
                    .onFailed(failedResponse -> LOGGER.error("Failed to load income [" + title + "]"))
                    .send();
        }
    }

    @Override
    public void onSaveIncome() {
        if (view.isValid()) {
            Income income = view.save();
            income.setDeductions(deductions);
            IncomeServiceFactory.INSTANCE
                    .create(income)
                    .onSuccess(response -> {
                        LOGGER.error("Income have been created successfully");
                    })
                    .onFailed(failedResponse -> LOGGER.error("Could not create new income"))
                    .send();
        }
    }

    @ListenTo(event = AddDedcutionEvent.class)
    public void onAddDeduction(DeductionEventContext context) {
        deductions.add(context.getDeduction());
    }

    @ListenTo(event = RemoveDeductionEvent.class)
    public void onRemoveDeduction(DeductionEventContext context) {
        deductions.remove(context.getDeduction());
    }

    @Override
    public void onCancel() {
        history().fireState("income");
    }
}
```

No we have two proxies one will operate on a new income instance and the other will load the income using the title we get from the url, and since we have two proxies now, then will also need two views, but we will reuse the `NewIncomeView` as we did with the proxies : 

* Edit the view as the following : 

```java
public class IncomeItemViewImpl extends BaseElementView<HTMLDivElement> implements IncomeItemView {

    private final HeaderAction saveAction = HeaderAction.create(Icons.ALL.save());
    private final HeaderAction editAction = HeaderAction.create(Icons.ALL.edit());

    @UiView(presentable = IncomeItemProxy.NewIncomeProxy.class)
    public static class NewIncomeView extends IncomeItemViewImpl {

    }

    @UiView(presentable = IncomeItemProxy.IncomeDetailsProxy.class)
    public static class IncomeDetailsView extends IncomeItemViewImpl {

    }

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

        titleBox = TextBox.create("Title")
                .focus()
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
                        .apply(card -> card
                                .addHeaderAction(saveAction
                                        .addClickListener(evt -> uiHandlers.onSaveIncome())
                                        .setTooltip("Save"))
                                .addHeaderAction(editAction
                                        .hide()
                                        .addClickListener(evt -> uiHandlers.onEditIncome())
                                        .setTooltip("Edit"))
                                .addHeaderAction(HeaderAction.create(Icons.ALL.cancel())
                                        .addClickListener(evt -> uiHandlers.onCancel())
                                        .setTooltip("Cancel"))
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

    @Override
    public void setReadOnly(boolean readonly) {
        fieldsGrouping.setReadOnly(readonly);
        saveAction.toggleDisplay(!readonly);
        editAction.toggleDisplay(readonly);
    }

    @Override
    public void edit(Income income) {
        this.income = income;
        titleBox.setValue(income.getTitle());
        amountBox.setValue(income.getAmount());
        taxBox.setValue(income.getTax());
        scheduleSelect.setValue(income.getSchedule());
    }

    @Override
    public Income save() {

        this.income.setAmount(amountBox.getValue());
        this.income.setTitle(titleBox.getValue());
        this.income.setTax(taxBox.getValue());
        this.income.setSchedule(scheduleSelect.getValue());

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
We now inherits the same view implementation twice, one for each presenter/proxy. we also added some functionality to set the view read only mode.

* We also rename the `NewIncomeView` to `IncomeItemView` and add the method required by the new proxies and view implementations : 

```java
public interface IncomeItemView extends ContentView, HasUiHandlers<IncomeItemView.NewIncomeUiHandlers> {
    void edit(Income income);
    Income save();

    boolean isValid();

    void setReadOnly(boolean readonly);

    interface NewIncomeUiHandlers extends UiHandlers {
        void onSaveIncome();
        void onCancel();
        void onEditIncome();
    }
}
```
* Now in order to update the view read only mode when we click edit or save actions, we will create and event, the event will be fired with a flag declaring the view as editable or not : 

```java
public class EditIncomeEventContext implements EventContext {
    private final boolean editable;

    public EditIncomeEventContext(boolean editable) {
        this.editable = editable;
    }

    public boolean isEditable() {
        return editable;
    }
}
```

```java
public class EditIncomeEvent implements DominoEvent<EditIncomeEventContext> {
    private final EditIncomeEventContext context;

    public EditIncomeEvent(boolean editable) {
        this.context = new EditIncomeEventContext(editable);
    }

    @Override
    public EditIncomeEventContext context() {
        return this.context;
    }
}
```

* Then we update the proxy to fire and listen to these events : 

```java
public abstract class IncomeItemProxy extends ViewBaseClientPresenter<IncomeItemView> implements IncomeItemView.NewIncomeUiHandlers {

    private static final Logger LOGGER = LoggerFactory.getLogger(IncomeItemProxy.class);
    protected List<Deduction> deductions;

    @PresenterProxy
    @AutoRoute(token = "new-income")
    @AutoReveal
    @Slot("content")
    @DependsOn(@EventsGroup(LayoutEvent.class))
    @OnStateChanged(NewIncomeEvent.class)
    public static class NewIncomeProxy extends IncomeItemProxy {

        @OnReveal
        public void editNewIncome() {
            view.edit(new Income());
            this.deductions = new ArrayList<>();
            view.setReadOnly(false);
        }
    }

    @PresenterProxy
    @AutoRoute(token = "income/:title")
    @AutoReveal
    @Slot("content")
    @DependsOn(@EventsGroup(LayoutEvent.class))
    @OnStateChanged(IncomeItemEvent.class)
    public static class IncomeDetailsProxy extends IncomeItemProxy {

        @PathParameter
        protected String title;

        @RoutingTokenFilter
        public static TokenFilter onRoutingFilter(String token) {
            return TokenFilter.startsWithPathFilter(token);
        }

        @OnReveal
        public void loadIncome() {
            IncomeServiceFactory.INSTANCE
                    .getIncome(title)
                    .onSuccess(income -> {
                        view.edit(income);
                        deductions = income.getDeductions();
                        view.setReadOnly(true);
                    })
                    .onFailed(failedResponse -> LOGGER.error("Failed to load income [" + title + "]"))
                    .send();
        }
    }

    @Override
    public void onSaveIncome() {
        if (view.isValid()) {
            Income income = view.save();
            income.setDeductions(deductions);
            IncomeServiceFactory.INSTANCE
                    .create(income)
                    .onSuccess(response -> {
                        fireEvent(EditIncomeEvent.class, new EditIncomeEvent(false));
                    })
                    .onFailed(failedResponse -> LOGGER.error("Could not create new income"))
                    .send();
        }
    }

    @ListenTo(event = AddDedcutionEvent.class)
    public void onAddDeduction(DeductionEventContext context) {
        deductions.add(context.getDeduction());
    }

    @ListenTo(event = RemoveDeductionEvent.class)
    public void onRemoveDeduction(DeductionEventContext context) {
        deductions.remove(context.getDeduction());
    }

    @Override
    public void onCancel() {
        history().fireState("income");
    }

    @ListenTo(event = EditIncomeEvent.class)
    public void onEditIncome(EditIncomeEventContext context) {
        view.setReadOnly(!context.isEditable());
    }

    @Override
    public void onEditIncome() {
        fireEvent(EditIncomeEvent.class, new EditIncomeEvent(true));
    }
}
```

Now we made the income work in both read-only modes, the next is to make the deductions follow the same approach, so we will edit the deductions proxy and views like the following : 

```java
public class DeductionProxy extends ViewBaseClientPresenter<DeductionView> implements DeductionView.DeductionsUiHandlers {

    @PresenterProxy
    @AutoRoute(token = "new-income")
    @AutoReveal
    @Slot("deductions")
    @DependsOn(@EventsGroup({NewIncomeEvent.class}))
    public static class NewIncomeDeductionProxy extends DeductionProxy {
        @OnReveal
        public void setEditable() {
            view.setReadOnly(false);
        }
    }

    @PresenterProxy
    @AutoRoute(token = "income/:title")
    @AutoReveal
    @Slot("deductions")
    @DependsOn(@EventsGroup({IncomeItemEvent.class}))
    public static class IncomeDeductionProxy extends DeductionProxy {

        @PathParameter
        String title;

        @RoutingTokenFilter
        public static TokenFilter onRoutingFilter(String token) {
            return TokenFilter.startsWithPathFilter(token);
        }

        @OnReveal
        public void loadIncomeDeductions() {
            IncomeServiceFactory.INSTANCE.getIncomeDeductions(title)
                    .onSuccess(response -> {
                        view.setDeductions(response.asList());
                        view.setReadOnly(true);
                    })
                    .send();
        }
    }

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

    @ListenTo(event = EditIncomeEvent.class)
    public void onEditIncome(EditIncomeEventContext context) {
        view.setReadOnly(!context.isEditable());
    }
}
````

```java
public interface DeductionView extends ContentView, HasUiHandlers<DeductionView.DeductionsUiHandlers> {

    void onDeductionAdded(Deduction deduction);
    void onDeductionRemoved(Deduction deduction);

    void setDeductions(List<Deduction> deductions);

    void setReadOnly(boolean readOnly);

    interface DeductionsUiHandlers extends UiHandlers {
        void onAddDeduction(String description, BigDecimal amount);
        void onRemoveDeduction(Deduction deduction);
    }
}
```

```java
public abstract class DeductionViewImpl extends BaseElementView<HTMLDivElement> implements DeductionView {

    private Row_12 addDeductionRow;
    private TableConfig<Deduction> tableConfig;

    @UiView(presentable = DeductionProxy.NewIncomeDeductionProxy.class)
    public static class NewIncomeDeductionsViewImpl extends DeductionViewImpl{}

    @UiView(presentable = DeductionProxy.IncomeDeductionProxy.class)
    public static class IncomeDetailsDeductionsViewImpl extends DeductionViewImpl{}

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

        tableConfig = new TableConfig<>();
        tableConfig
                .addColumn(ColumnConfig.<Deduction>create("description", "Description")
                        .setCellRenderer(cellInfo -> TextNode.of(cellInfo.getRecord().getDescription())))
                .addColumn(ColumnConfig.<Deduction>create("amount", "Amount")
                        .setCellRenderer(cellInfo -> TextNode.of(cellInfo.getRecord().getAmount().toString())))
                .addColumn(ColumnConfig.<Deduction>create("actions", "Actions")
                        .setCellRenderer(cellInfo -> Icons.ALL.delete()
                                .clickable()
                                .addClickListener(evt -> uiHandlers.onRemoveDeduction(cellInfo.getRecord()))
                                .asElement()
                        ));

        EmptyStatePlugin<Deduction> noDeductions = new EmptyStatePlugin<>(Icons.ALL.list(), "No Deductions");
        noDeductions.getEmptyState().style().remove(Styles.vertical_center);
        tableConfig.addPlugin(noDeductions);

        dataStore = new LocalListDataStore<>();

        dataTable = new DataTable<>(tableConfig, dataStore);

        addDeductionRow = Row.create();
        DominoElement.of(root)
                .appendChild(addDeductionRow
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
    public void setReadOnly(boolean readOnly) {
        addDeductionRow.toggleDisplay(!readOnly);
        tableConfig.getColumnByName("actions")
                .toggleDisplay(!readOnly);
    }

    @Override
    public void setDeductions(List<Deduction> deductions) {
        dataStore.addRecords(deductions);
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


