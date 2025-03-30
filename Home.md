Welcome to the CS690-FinalProject wiki!

# Business Requirement

* Create a program that helps to improve control over spending.


# Use Cases

* [UC1] Track Expenses
    * [FR1](https://github.com/gamebr8ker/CS690-FinalProject/issues/1): Have an Expense Category system, to create, edit, and delete Categories of expenses.
    * [FR2](https://github.com/gamebr8ker/CS690-FinalProject/issues/2): Have an Expense Entry system, to create, edit, and delete expenses.
    * [FR3](https://github.com/gamebr8ker/CS690-FinalProject/issues/3): Make expenses assignable to Expense Categories.
    * [FR4](https://github.com/gamebr8ker/CS690-FinalProject/issues/4): Review Expenses per [Category, Date].
    
    * [NFR1](https://github.com/gamebr8ker/CS690-FinalProject/issues/13): [Robustness] Gracefully handle expenses that are not assigned to a Category in Reporting


---
* [UC2] Set Budgets
    * [FR5](https://github.com/gamebr8ker/CS690-FinalProject/issues/5): Have a Budget attribute for each Expense Category.
    * [FR6](https://github.com/gamebr8ker/CS690-FinalProject/issues/6): Have the ability to edit the Budget for a Category, via the Category (Edit) System.
    * [FR7](https://github.com/gamebr8ker/CS690-FinalProject/issues/7): Have a Notification System, to notify the user when a Category's expenses are within some range of the budget.
    * [FR8](https://github.com/gamebr8ker/CS690-FinalProject/issues/8): Review Budgets per [Category, Date].
    
    * [NFR2](https://github.com/gamebr8ker/CS690-FinalProject/issues/12): [Robustness] Gracefully handle "no budget" Categories in Reporting.
    * [NFR3](https://github.com/gamebr8ker/CS690-FinalProject/issues/16): [Usability] Allow Budgets and other Category information to be edited in the same place


---
* [UC3] Get Reminders for Upcoming Bills
    * [FR9](https://github.com/gamebr8ker/CS690-FinalProject/issues/9): Have a Notification System, to allow user to create alerts for upcoming bills based on [Days' notice, Day of Month]
    * [FR10](https://github.com/gamebr8ker/CS690-FinalProject/issues/10): Notification System should allow user to create, edit, and delete Notifications/Reminders.
    * [FR11](https://github.com/gamebr8ker/CS690-FinalProject/issues/11): Display all active Notifications / Reminders currently set by the user.


---
* [[NFR4]](https://github.com/gamebr8ker/CS690-FinalProject/issues/14) [Security] Stores no personal / sensitive data

* [[NFR5]](https://github.com/gamebr8ker/CS690-FinalProject/issues/15) [Interoperability] Store app data in common / accessible format(s)