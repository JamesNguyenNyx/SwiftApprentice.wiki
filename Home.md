# Welcome to the SwiftApprentice wiki!
## Table views and navigation controllers
* A table view show a list of things. 
* The navigation controller allows to build a hierarchy of screens that lead from one to another.
* Tables display their data in cells. A cell is related to a row but it's not exactly the same. A cell is a view that shows a row of data that happens to be visible at that moment. If table can show 10 rows at a time on the screen, then it only has 10 cells, even though there may be hundreds of rows with actual data. Whenever a row scrolls off the screen and becomes invisible, its cell will be re-used for a new row that scrolls in to the screen.
* Reuse identifier on the cell. This is an internal name that the table view uses to find free cells to reuse when rows scroll off the screen and new rows must become visible.The table needs to assign cells to those new rows, and recycling existing cells is more efficient than creating new cells. This technique is what makes table views scroll smoothly. Reuse identifiers are also important for when you want to display different types of cells in the same table. 
## TableViewDataSource
* The data source is the link between your data and the table view. The table view needs to know how many rows of data it has and how it should display each of those rows. Dump that data into the table view's. 
![](/Users/JamesNguyen/Pictures/jn-logo_png.png)