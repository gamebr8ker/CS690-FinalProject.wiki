* ## __Home Screen__ Select mode:
    <br> _Create / Edit Expenses_
    <br> _Create / Edit Expense Categories_
    <br> _Create / Edit Notifications_
    <br> _Performance_

<br>
<br>

* ## __Create / Edit Expenses__
    * Select mode:
        <br> _Create New_
        <br> _Edit_
        <br> _Home_


    * Create New
        * Enter Loop: Loop_NewExpense
          * Enter Description
          * Enter Date
          * Enter Amount
          * Enter Expense Category
          * Save Data
          * Enter `end` or `continue`
            * `end` stops the loop. Returns to top of _Create / Edit Expenses_ mode
            * `continue` returns to the top of the loop


    * Edit
        * Enter Loop: Loop_EditExpense
          * App displays list of expenses
          * Enter id of expense to edit
          * Enter Loop: Loop_EditExpense_Selected
            * Select field to edit (Description, Date, Amount, or Category), or `delete` to delete the notification
            * Enter new value for selected field
            * Save Data
            * App displays list of fields for the selected expense again
            * Select different field to edit, or `end` to exit _Loop_EditExpense_Selected_
              * `end` returns to the top of _Loop_EditExpense_

          * Enter different id of expense to edit, or `end` to exit _Loop_EditExpense_
            * `end` stops the loop. Returns to top of _Create / Edit Expenses_ mode


    * Home
        * Returns to _Home Screen_


<br>
<br>


* ## __Create / Edit Expense Categories__
    * Select mode:
        <br> _Create New_
        <br> _Edit_
        <br> _Home_
    * Create New
        * Enter Loop: Loop_NewCategory
          * Enter Category Name
          * Enter Budget Amount
          * Save Data
          * Enter `end` or `continue`
            * `end` stops the loop. Returns to top of _Create / Edit Expense Categories_ mode
            * `continue` returns to the top of the _Loop_NewCategory_ loop


    * Edit
        * Enter Loop: Loop_EditExpenseCategory
          * App displays list of Expense Categories
          * Enter id of Category to edit
          * Enter Loop: Loop_EditExpCategory_Selected
            * Select field to edit (Name, Budget Amount, Enabled), or `delete` to delete the notification
            * Enter new value for selected field
            * Save Data
            * App displays list of fields for the selected expense again
            * Select different field to edit, or `end` to exit _Loop_EditExpCategory_Selected_
              * `end` returns to the top of _Loop_EditExpenseCategory_

          * Enter different id of Category to edit, or `end` to exit _Loop_EditExpenseCategory_
            * `end` stops the loop. Returns to top of _Create / Edit Expense Categories_ mode

    * Home
        * Returns to _Home Screen_


<br>
<br>


* ## __Create / Edit Notifications__
    * Select mode: 
        <br> _Bill Notification_
        <br> _Budget Notification_
    

    * Bill Notification
        * Select mode:
            <br> _Create New_
            <br> _Edit_
            <br> _Home_
        

        * Create New
            * Enter Loop: Loop_NewBillNotification
              * Enter Description
              * Enter Due Day: 15
              * Amount
              * Save Data
              * Enter `end` or `continue`
                * `end` stops the loop. Returns to top of _Bill Notification_ mode
                * `continue` returns to the top of the _Loop_NewBillNotification_ loop


        * Edit
            * Enter Loop: Loop_EditBillNotification
              * App displays list of Bill Notifications (includes Enabled and Disabled Notifications)
              * Enter id of Bill Notification to edit
              * Enter Loop: Loop_EditBillNotification_Selected
                * Select field to edit (Name, Budget Amount, Enabled), or `delete` to delete the notification
                * Enter new value for selected field
                * Save Data
                * App displays list of fields for the selected Bill Notification again
                * Select different field to edit, or `end` to exit _Loop_EditBillNotification_Selected_
                  * `end` returns to the top of _Loop_EditBillNotification_

              * Enter different id of Bill Notification to edit, or `end` to exit _Loop_EditBillNotification_
                * `end` stops the loop. Returns to top of _Create / Edit Notifications_ mode


        * Home
            * Returns to _Home Screen_




    * Budget Notification
        * Select mode:
            <br> _Create New_
            <br> _Edit_
            <br> _Home_
        

        * Create New
            * Enter Loop: Loop_NewBudgetNotification
              * Enter Threshold Day: 15
              * Enter Threshold Percent: 75.0
              * Enter Expense Category
              * Save Data
              * Enter `end` or `continue`
                * `end` stops the loop. Returns to top of _Budget Notification_ mode
                * `continue` returns to the top of the _Loop_NewBudgetNotification_ loop


        * Edit
            * Enter Loop: Loop_EditBudgetNotification
              * App displays list of Budget Notifications (includes Enabled and Disabled Notifications)
              * Enter id of Budget Notification to edit
              * Enter Loop: Loop_EditBudgetNotification_Selected
                * Select field to edit (Threshold Day, Threshold Percent, Expense Category, Enabled, Visible), or `delete` to delete the notification
                * Enter new value for selected field
                * Save Data
                * App displays list of fields for the selected Budget Notification again
                * Select different field to edit, or `end` to exit _Loop_EditBudgetNotification_Selected_
                  * `end` returns to the top of _Loop_EditBudgetNotification_

              * Enter different id of Budget Notification to edit, or `end` to exit _Loop_EditBudgetNotification_
                * `end` stops the loop. Returns to top of _Create / Edit Notifications_ mode


        * Home
            * Returns to _Home Screen_


<br>
<br>


* ## __Performance__
    * Enter Loop: Loop_ReviewPerformance
        * App displays Year to date (YTD) Expense and Budget info for all categories by default.
        * Select: _Filter Date_, _Filter Category_, _Home_
        * Filter Date:
            * Select either: YTD, Last 3 months, Last 6 Months, Last 12 Months, All
            * App returns to top of _Loop_ReviewPerformance_ with selected date filter in place.

        * Filter Category:
            * Select a single category or "All"
            * App returns to top of _Loop_ReviewPerformance_ with selected category filter in place.

        * Home:
            * Returns to _Home Screen_
