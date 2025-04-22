How to use the application.

<br>

# Run the Application
* Follow the steps in [Documentation - Deployment](https://github.com/gamebr8ker/CS690-FinalProject/wiki/Documentation-%E2%80%90-Deployment) to run the program locally.

<br>

# Usage
* The home screen displays any triggered Bill and Budget Notifications.
* The home screen displays a menu of actions:
    * Create / Edit Expenses
    * Create / Edit Categories
    * Create / Edit Notifications
    * Performance

<br>

![SS1_Home Screen](https://github.com/user-attachments/assets/33fc12f7-f5fd-4419-a44c-52c69c9c3765)




<br>

---
* Use __Create / Edit Expenses__ when creating or modifying individual Expenses.
    * Select _Create_ to create a new Expense entry
        * You will be prompted to enter a: Expense Description, Date, Amount, and Expense Category


    * Select _Edit_ to modify (or delete) an existing Expense entry
        * You will first be prompted to select an Expense entry to modify
            * If you want to go back to a previous menu, select an Expense and then select the "Back" option.
        * Select a property of the Expense to modify: Description, Date, Amount, Expense Category
            * Or Select "Delete" to delete the Expense entry

    <br>

    ![SS2_Expenses Main](https://github.com/user-attachments/assets/016d62cb-580e-4031-9474-04ee133c8af8)


<br>

---
* Use __Create / Edit Categories__ when creating or modifying Categories that Expenses can be assigned to.
    * Select _Create_ to create a new Expense Category
        * You will be prompted to enter a: Category Name, and Budget Amount


    * Select _Edit_ to modify an existing Expense entry
        * You will first be prompted to select a Category to modify
            * If you want to go back to a previous menu, select a Category and then select the "Back" option.
        * Select a property of the Category to modify: Name, Budget Amount, Enabled
            * Or Select "Delete" to delete the Category

    <br>

    ![SS3_Categories Main](https://github.com/user-attachments/assets/9678fe19-cc21-4aef-b1b8-04706d45c312)


<br> 

---
* Use __Create / Edit Notifications__ when creating or modifying Notifications for upcoming bills or for budget limits.

    <br>

    ![SS4_Notifications Main](https://github.com/user-attachments/assets/09cdff77-f4f6-4c20-b1ce-6f10b8e0637a)

    <br>
    
    * Use __Create / Edit Bill Notifications__ to create notifications for some specific expense that occurs monthly
        * Select _Create_ to create a new Bill Notification
            * You will be prompted to enter a: Description, Due_Day, and Amount

        * Select _Edit_ to modify an existing Bill Notification
            * You will first be prompted to select a Bill Notification to modify
                * If you want to go back to a previous menu, select a Notification and then select the "Back" option.
            * Select a property of the Bill Notification to modify: Description, Due_Day, Amount, Enabled
                * Or select "Delete" to delete the Bill Notification

    ![SS5_Bill Notifications Main](https://github.com/user-attachments/assets/bb206c96-26b2-44d1-9861-50ce2427ab99)

    <br>
    <br>



    * Use __Create / Edit Budget Notifications__ to create notifications for when a Category's monthly expenses are within some range of the budget before some day of the month.
        * Select _Create_ to create a new Budget Notification
            * You will be prompted to enter a: Threshold_Day, Tolerance_Percent, Expense Category ID
            * Threshold_Day is the cutoff day of the month. If (expenses / budget) exceed the Tolerance_Percent before the Threshold_Day, a notification will be generated. If this happens after the Threshold_Day, no notification will be generated.

        * Select _Edit_ to modify an existing Budget Notification
            * You will first be prompted to select a Budget Notification to modify
                * If you want to go back to a previous menu, select a Notification and then select the "Back" option.
            * Select a property of the Budget Notification to modify: Threshold_Day, Tolerance_Percent, ExpenseCategoryID, Enabled
                * Or select "Delete" to delete the Budget Notification

    ![SS6_Budget Notifications Main](https://github.com/user-attachments/assets/b47edcc2-972b-4614-81a5-e52171cd32b5)


<br>

---
* Use __Performance__ when reviewing historic Expense and Budget summaries by [Category, Month, Year]
    * This generates a table, grouping Expense amounts by [Category, Month, Year]. This allows you to compare Spend vs Budget on a monthly basis.

    ![SS7_Performance Main](https://github.com/user-attachments/assets/c96ce218-7262-4e16-97cf-794f63ec8ede)

