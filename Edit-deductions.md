### Edit deductions

In this part of the tutorial we will expose a new slot in the new income screen, we will reveal the list to add and delete deduction on an income in this slot, the deduction proxy will fire events when ever a deduction is added or removed, the new income proxy will listen to these events and populate a list for the income we are going to create, this proxy will only be activate when the new income proxy is active.

* In `income-frontend` module add a new proxy `DeductionProxy`
```java
