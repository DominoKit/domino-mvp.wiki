## Tutorial - Domino-Wallet

In this tutorial we are going to use domino-mvp to implement a simple wallet application that tracks the daily expenses.

### Prerequisites

* Intellij
* Java 8
* Maven
* Domino-ui for implementing the views.

### Project description

The application will include three main pages: **Income**, **Budget**, and **Expenses**, we will also need to start by implementing a layout.

In the income page the user can define an income and sets the income amount, the tax percentage, add list of deductions and a schedule for the income, then in the budget screen he can define a budget from a specific income for a specific category of expenses, while in the expenses screen he can add his daily expenses for each budget.

### Screens details

* #### Layout
![Layout](https://i.imgur.com/ErXL6QF.png)

The layout is simple, we need to implement a simple header, with a left side menu, and a center content panel, when we select a menu item from the left panel we open the designated screen in the center content panel, and we change the url to match the opened screen.

* #### Income
![Income](https://i.imgur.com/ViVa9Dk.png)

In the income screen we will display a simple data table that list all defined incomes, we will also have a button to add a new income.

when we click the new income button we should navigate to  new screen that contains a form to add a new income:

![new income](https://i.imgur.com/lgdCZA8.png)

in this screen we will fill in the title, amount, tax and the schedule of the income, and will also add a list of deductions to that income.

From the main income screen when ever the user double click on an income record we will open a screen that displays the details of the income in read-only mode, there will be an edit button, when clicked we switch to edit mode and show a save button, when save button is clicked we update the record and display it in read-only mode again.

![income details](https://i.imgur.com/D7lHbbL.png)


* #### Budget

![budgets screen](https://i.imgur.com/7RUtqt4.png)

The budget screen will be the same as the income screen but simpler, since we dont have any sub-items list in this one, so we only implement a simple form for add a new budget, in this form we will set a ttile for the budget, an amount and select one of the predefined incomes.

* #### Expenses

![Expenses](https://i.imgur.com/uqKBUmb.png)

in this screen we will simply add a new expenses record, by filling in the amount, the description , date ,and select a specific budget to link this record with.

> Note that in this tutorial we are not going to explain the UI details unless it is something we need to understand to make idea clear in the mvp context.


### The source code for this tutorial will be available as a github repository.

***

Next : 

* [[Create project]]




