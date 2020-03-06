## Data Models
### Entities
* User
* Flat
* Payment
  * Fixed
  * Variable
* User_Schedule

### Diagram
![](https://user-images.githubusercontent.com/42757966/76045839-1a233d80-5fc3-11ea-9872-1f2f662d5b4d.jpg)

### Description

![](https://user-images.githubusercontent.com/42757966/76045839-1a233d80-5fc3-11ea-9872-1f2f662d5b4d.jpg)

The user entity represents a singular flat tenant, with the primary key being the username the user registers with.  

The flat entity represents a singular flat which contains users, payments and schedules  

The payment entity represents all the payments a user can make towards the flat, the PaymentType is configured with an enum that displays the various options a payment can be made towards. Recurring payments can also be made as a side option.   

The fixed boolean means the cost is the same for every recurring payment. The start date and end date are for recurring payments, for one off payments, there is no end date.  

The schedules represent any time off, or any chores to be added.


NB - The underlining means primary/composite keys
