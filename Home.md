Welcome to the CS690-FinalProject (Expense Tracker) wiki!



# Project Scenario
(Original / Full-Text)
***Scenario: A Day in the Life of Daniel***

**Morning**

Daniel buys his usual morning coffee and breakfast, tapping his card without thinking much about the cost. As he walks to work, he wonders, “How much have I spent on coffee this month?” He knows it’s probably more than he intended, but he hasn’t been keeping track.

**Late Morning**

At his desk, Daniel checks his bank balance and notices a lower amount than expected. “What did I spend so much on?” he thinks, scrolling through his transactions. He sees several small purchases that added up quickly but wishes he had a clearer breakdown of where his money was going.

**Lunch**

During lunch, Daniel chats with his friend Emma, who tells him she uses a budgeting system to manage her finances. “I categorize my spending and set limits,” she says. Daniel likes the idea but feels overwhelmed by spreadsheets and numbers.

**Afternoon**

Later in the day, Daniel remembers a bill that’s due next week. “I need to make sure I have enough left over for rent and utilities,” he thinks, realizing he doesn’t have a clear way to track upcoming payments.

**Evening**

As Daniel reflects on his financial habits, he realizes he wants to be more intentional with his spending. “If I had a tool to track expenses, set budgets, and get reminders for upcoming bills, I’d feel more in control,” he resolves.


<br/>
<br/>
<br/>
<br/>
<br/>


# Business Requirement

* Create a program that helps to improve money management by leveraging simple budget and expense tracking.

<br/>
<br/>
<br/>

# Use Cases

* [UC1] Track Expenses
    * [FR1](https://github.com/gamebr8ker/CS690-FinalProject/issues/1): Have an Expense Category system, to create, edit, and delete Categories of expenses.
    * [FR2](https://github.com/gamebr8ker/CS690-FinalProject/issues/2): Have an Expense Entry system, to create, edit, and delete expenses.
    * [FR3](https://github.com/gamebr8ker/CS690-FinalProject/issues/3): Make expenses assignable to Expense Categories.


---
* [UC2] Set Budgets
    * [FR5](https://github.com/gamebr8ker/CS690-FinalProject/issues/5): Have a Budget attribute for each Expense Category.
    * [FR6](https://github.com/gamebr8ker/CS690-FinalProject/issues/6): Have the ability to edit the Budget for a Category, via the Category (Edit) System.
    * [FR7](https://github.com/gamebr8ker/CS690-FinalProject/issues/7): Have a Notification System, to notify the user when a Category's expenses are within some range of the budget.
    * [NFR3](https://github.com/gamebr8ker/CS690-FinalProject/issues/16): [Usability] Allow Budgets and other Category information to be edited in the same place


---
* [UC3] Get Reminders for Upcoming Bills
    * [FR9](https://github.com/gamebr8ker/CS690-FinalProject/issues/9): Have a Notification System, to allow user to create alerts for upcoming bills based on [Days' notice, Day of Month]
    * [FR10](https://github.com/gamebr8ker/CS690-FinalProject/issues/10): Notification System should allow user to create, edit, and delete Notifications/Reminders.
    * [FR11](https://github.com/gamebr8ker/CS690-FinalProject/issues/11): Display all active Notifications / Reminders currently set by the user.


---
* [UC4] Summarize Budget and Expense Data
    * [FR4](https://github.com/gamebr8ker/CS690-FinalProject/issues/4): Review Expenses per [Category, Date].

    * [FR8](https://github.com/gamebr8ker/CS690-FinalProject/issues/8): Review Budgets per [Category, Date].
    
    * [NFR1](https://github.com/gamebr8ker/CS690-FinalProject/issues/13): [Robustness] Gracefully handle expenses that are not assigned to a Category in Reporting

    * [NFR2](https://github.com/gamebr8ker/CS690-FinalProject/issues/12): [Robustness] Gracefully handle "no budget" Categories in Reporting.


---
* [[NFR4]](https://github.com/gamebr8ker/CS690-FinalProject/issues/14) [Security] Stores no personal / sensitive data

* [[NFR5]](https://github.com/gamebr8ker/CS690-FinalProject/issues/15) [Interoperability] Store app data in common / accessible format(s)

* [NFR6](https://github.com/gamebr8ker/CS690-FinalProject/issues/17) [Usability] Use a clean, simple to navigate User Interface

<br/>
<br/>
<br/>
<br/>
<br/>

# Constraints (Project Level)
    
1. Application (including User Interface) must be designed as a Console Project using Dotnet Version 8.
2. Data storage will be limited to individual, common-format files rather than a dedicated database due to complexity limitations.
