## Agenda
* Discuss lofi models
* Discuss data models
* Split into groups and allocate work

## Attendance
Not present:
* Lucas
* Dhruv
* Vaibhav
* Ken 

## Minutes
* Discussion of lo-fi models
  * Navigation panel - on the side, click on users to show details and edit your own as a popup.
  * Payments page - large box where you can enter details for new payment and type (e.g. ongoing) - what the payment is for, recurring rate, cost, when it starts and ends. If not a fixed payment, have to enter a new amount each week. Scrollable panel of all current payments. Select payment to view more details. Can click to say you have paid a bill and the page shows who has paid.
  * Dashboard - tick boxes with chores for the day and panel of upcoming payments 
  * Style - slightly rounded boxes where possible
* Data models
  * One-to-many between flat and users
  * Discussion about using enums vs the number of days between recurring payments - decided to go with enums
* Sign up page and login screen 
  * People can be associated with 0 or 1 flats - user profile continues to exist if leaves flat
  * Create an account, if not in a flat, create a flat or request access to a flat via email
  * Adding users - type a specific email for the user and it sends them an invite 
* Splitting up into groups 
  * Groups - Main panel, unit tests framework, database entity class setup, user accounts & authorisation
  * Need to set up a testing framework for all teams to use but teams make their own tests
  * Immediately needs to make a screen with navigation panel so each group can access their component
* Database setup backend
  *Every time you start C# program, starts a new DB and automatically inserts test data into it
* Issue template
  * Every work item needs an issue associated with it 
  * What flags do we want on issues: bug, documentation, duplicate, feature
* Teams and work to be completed before next meeting 
  * Team 1: Jed, Mitchell, Gargi, Jainal, Lucas - User accounts
  * Team 2: Maddie, James, Raghav, Lola, Dhruv - Unit tests & issues template
  * Team 3: Nathan, Yathu, Yifei, WilbertGui, Joshua, Vaibhav - Outline of the screen with navigation panel and component for the main panel
  * Team 4: Hong, Bryan, Richard, Wendy, Jun Han, Ken - Database entity class set up
* Distributing initial work then distributing features later
* Make sure everyone reads workflow on assignment 1 handout
* Knowledge pass-on
  * How-to's for running locally, running DB etc - currently some info in readMe
* Branches prefixed with feature ID then lowercase dash-separated names

* Next meeting
  * Have teamwork finished by Wednesday
  * Allocating features to teams 
 