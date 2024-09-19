## Users
| Column Name| Data Type| Details |
| :--------: | :------: | :-----: |
| id | integer | primary key |
| name | text | not null |
| email | text | not null, unique |

## Budgets
| Column Name| Data Type| Details |
| :--------: | :------: | :-----: |
| id | integer | primary key |
| name | text | not null |
| amount_per_month | integer | not null|
| start_date | date | not null|
| end_date | date | |
| userId | integer | not null|
|icon|text||
- `userId` references `users` table

## Templates
| Column Name| Data Type| Details |
| :--------: | :------: | :-----: |
|id|integer|primary key|
|userId|integer|not null|
|name|text|not null|
- `userId` references `users` table

## Transactions
| Column Name| Data Type| Details |
| :--------: | :------: | :-----: |
|id|integer|primary key|
|amount|integer |not null|
|date|date|not null|
|name|text|not null|
|description|text||
|userId|integer|not null|
|budgetId|integer|not null|
- `userId` references `users` table
- `budgetId` references `budgets` table

## Vendors
| Column Name| Data Type| Details |
| :--------: | :------: | :-----: |
|id|integer|primary key|
|vendorName|text|not null|
|budgetName|text|not null|
|userId|integer|not null|
- `userId` references `users` table
- `vendorName` references `transactions` table
- `budgetName` references `budgets` table

## Template Budgets
| Column Name| Data Type| Details |
| :--------: | :------: | :-----: |
|id|integer|primary key|
|budget_name|text|not null|
|tempalteId|integer|not null|
- `budgetId` references `budgets` table
- `templateId` references `templates` table

## Save Goals
| Column Name| Data Type| Details |
| :--------: | :------: | :-----: |
|id|integer|primary key|
|name|text|not null|
|description|text||
|cost|integer |not null|
|start_date|date|notnull|
|end_date|date|not null|
|icon|text||
|userId|integer|not null|
- `userId` references `users` table

## Total Expenses
| Column Name| Data Type| Details |
| :--------: | :------: | :-----: |
|id|integer|primary key|
|total_budgeted_amount|integer |not null|
|total_spent_amount|integer |not null|
|month| date| not null|
|userId|integer|not null|
- `userId` references `users` table