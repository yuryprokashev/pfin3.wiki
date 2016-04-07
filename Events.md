# Events in Expense Application
Here is documented list of events, that application handles.

***

## User created Сonfirmed Expense
It means, User saved a fact of Expense into pfin.expenses collection via Expense Input Form. This Expense object must have:

'labels.isDeleted'=False

'labels.isConfirmed'=True

In this case pfin server updates User profile - user.events.numberOfNewExpensesFacts.

Then pfin server checks, if exprec server should be notified that there is enough new data to make new recommendations.

***

## User deleted Сonfirmed Expense
It means, User clicked Delete button in the Expense List, and this Expense object must now have:

'labels.isDeleted'=True

'labels.isConfirmed'=False

### Business Sense
User entered this Expense by mistake and wants to delete it

In this case pfin server updates User profile - user.events.numberOfNewExpensesFacts.

Then pfin server checks, if exprec server should be notified that there is enough new data to make new recommendations.

***

## User confirmed Recommended Expense
It means, User clicked Confirm button in Recommended Expenses List. And Expense object must now have:

'labels.isDeleted'=False

'labels.isConfirmed'=True

In this case pfin server updates User profile - user.events.numberOfNewExpensesFacts.

Then pfin server checks, if exprec server should be notified that there is enough new data to make new recommendations.

***

## User rejects Recommended Expense.
It means, User has clicked Reject button in Recommended Expenses List. And Expense object must now have:

'labels.isDeleted'=True

'labels.isConfirmed'=False

In this case pfin server updates User profile - user.events.numberOfNewExpensesFacts.

Then pfin server checks, if exprec server should be notified that there is enough new data to make new recommendations.