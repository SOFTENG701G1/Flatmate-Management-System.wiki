[Meeting Team Hong 2020 03 06]

# Entities
* User
* Flat
* Payment
  * Fixed
  * Variable
* User_Schedule

# Diagram
![](https://user-images.githubusercontent.com/42757966/76045839-1a233d80-5fc3-11ea-9872-1f2f662d5b4d.jpg)

NB - The underlining means primary/composite keys

# Description
## Flat
Represents a singular flat which contains users, payments and schedules.

## User
Represents a singular flat tenant.

Primary key: username the user registers with

(Need to add BankAccount field)

## Payment
Represents all the payments a user can make towards the flat.
* PaymentType: an enum of the various options a payment can be made towards
* Recurring: an enum of frequency of payments

  [Only needed for recurring payments]
  * Fixed: if true, the cost is the same for every recurring payment. Otherwise, variable
  * EndDate: only appears for recurring payments

For one-off payments, StartDate serves as the due date and there is no EndDate.

*Update 12/03/2020* - Payments also has a Description Field

## User_Schedule
Represents time away from the flat or chores (to be added in the future).

The start and end date are assigned when the user selects the period of time they are away for. 



