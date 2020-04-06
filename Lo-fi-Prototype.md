[Dashboard](https://imgur.com/a/0kJPhzs)
![Dashboard](https://i.imgur.com/bTOb3KM.jpg)
* Left panel containing upcoming payments would be scrollable. With hairline to indicate bottom of its region
* Upper right button would be where you receive invites to flats

[Flat Members](https://imgur.com/k6kk5hb)
![Flat Members](https://i.imgur.com/k6kk5hb.jpg)
* Selecting Flat member would bring up the information panel without the edit button
* Selecting your own icon in top left would bring up the Information panel with the edit button

[Payment](https://imgur.com/a/tKA8vTK)
![Payment](https://i.imgur.com/bpb4yX4.jpg)
* This panel is missing the side navigation menu, however it will be visible
* Left panel containing current payments is scrollable

[Chores](https://imgur.com/ogP5nVE)

*Initial Lo-Fi Design*

![Chores](https://i.imgur.com/ogP5nVE.png)
* Chores screen for adding new chores and seeing overview of the whole flats chores
* Would update weekly (further implementation)
* Tabs to sort by flat member or the whole flat
* Can click on chore to get longer description, red button (placeholder) to edit the chore, green box (placeholder) to mark the chore as complete
* Add chore button at the bottom creates popup to add a chore

*Updated Lo-Fi Draft Design*

![Chores](https://i.imgur.com/xNHVv3t.png)
* Chores component has been reimagined and redesigned to form a calendar view rather than a table with tabs
* This was done because of payments being unintuitive and difficult to see in a tab view
* Calendar view is represented as a table
    * Rows are chores
    * Columns are the days of the week
    * The person assigned to the corresponding chore is the assignee
* As days pass, the corresponding column will be greyed out
* Late chores will highlight red if the day has passed and it has not been marked complete
* To mark complete, simply click on the cell/name of assignee, which will turn the cell to green
* Add a new chore in the top left corner
* Future implementations: navigate week by week