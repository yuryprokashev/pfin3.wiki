# Status model for Expense
## collection name
expenses
## example
{
"_id": "00d1a838-2981-93a5-7a6b-11d8eda7ccaa",
"date": new Date("2016-03-26T00:00:00+0300"),
"amount": 900,
"currency": 1,
"category": 1,
"description": "RECOMMENDER!! RESTAURANT",
"user": "56c0497bece6f1bf4e6253a1",
"createdAt": new Date("2016-03-26T00:00:00+0300"),
"labels": {
"isDeleted": false,
"isConfirmed": true
}
}
## expense.labels
Labels are used to communicate status of each expense
Now there are two labels: isConfirmed and isDeleted.
- [is Confirmed, isDeleted]
- [0, 0} - this is recommended expense. It should be displayed to User in RecommendedExpenseList only.
- [1, 0] - this is confirmed expense. It should be displayed to User in Expense List (which contains expense facts, not expense recommendations). New expense created by User has this label vector. Recommended expense will become confirmed, when User will press 'Confirm' button in RecommendedExpenseList.
- [0, 1] - this is deleted expense. Either User has deleted it from ExpenseList(where expense facts are stored), or user has rejected it in RecommendedExpenseList. Both user actions actually mean, that it is not a valid example for Expense Recommender.
- [1, 1] - impossible combination of labels.