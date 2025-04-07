* __Home Screen__ Select mode:
    <br> _Create / Edit Expenses_
    <br> _Create / Edit Expense Categories_
    <br> _Create / Edit Notifications_
    <br> _Performance_

<br>

* __Create / Edit Expenses__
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
            * Select field to edit (Description, Date, Amount, or Category)
            * Enter new value for selected field
            * Save Data
            * App displays list of fields for the selected expense again
            * Select different field to edit, or `end` to exit _Loop_EditExpense_Selected_
              * `end` returns to the top of _Loop_EditExpense_

          * Enter different id of expense to edit, or `end` to exit _Loop_EditExpense_
            * `end` stops the loop. Returns to top of _Create / Edit Expenses_ mode

    * Home
        * Returns to _Home Screen_

---

* __Create / Edit Expense Categories__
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
            * Select field to edit (Name, Budget Amount, Enabled)
            * Enter new value for selected field
            * Save Data
            * App displays list of fields for the selected expense again
            * Select different field to edit, or `end` to exit _Loop_EditExpCategory_Selected_
              * `end` returns to the top of _Loop_EditExpenseCategory_

          * Enter different id of Category to edit, or `end` to exit _Loop_EditExpenseCategory_
            * `end` stops the loop. Returns to top of _Create / Edit Expense Categories_ mode

    * Home
        * Returns to _Home Screen_
