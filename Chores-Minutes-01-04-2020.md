### 01/04/2020
Design Meeting: Sam, Ryan, Vanessa
Meeting Goal: to create UI idea design for chores and get a LoFi design

---

IDEA: Converting chores into a table
- Concept of time needed
- Need to track the current day

![Lofi](https://i.imgur.com/xNHVv3t.png)
- To add new chore, click the plus button on the first cell of table
- This leads to a popup modal where user can fill out details
- The day of week are just buttons from Monday-Sunday
- When added, a new row is generated
- To edit/delete chores, click the chore header on the left
- To mark chores as done, click the corresponding cell with the assignee name and it will turn green
- Concept of time is important here - to keep track of what day it is, all “past” days from the current day will be greyed out on the cell
- If a chore has NOT been completed and is late, the cell will turn red
- When a week passes, everything gets refreshed (future scope)

#### Model Classes + Data representation
Chores
- ID
- title
- assignee
- Description
- completed
- dueDate (Monday to Sunday ENUMS)
- recurring (redundant, leave in but don’t use)

Week
- startDate
- ID
- flatChores (table mapping?
- flatID
- choreID
- weekID

#### Frontend First step
- Call API (perhaps mock API + dummy data like what Jake did before)
- Get object/data
- Parse it
- Show it and format it to this implementation

#### Team Split:
Backend: Sean, Sam, Logan, Jaedyn, Marc/Iain
Frontend: Ryan, Vanessa, Jake, Aziz, Marc/Iain

#### Todo:
- Show and ask everyone for their opinion on this minimal design
- Meeting for Frontend to get started on implementation with fake data
- Meeting for Backend to start working on whatever should be done first (backend should decide)
