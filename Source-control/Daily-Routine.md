# Daily Routine

## Working With Source Control

Following are the steps to go through daily when working with code in source control.

Depending on the complexity of your changes, you may go through this routine more often than once a day.

---

### Starting New Work?

See [Branching Strategy][branching] for when and how to create a branch.

---

### 1. Day Begins: Fetch & Pull

* __Fetch__ to see if others are working in the same branch, or have pushed some 
changes you need.
* __Pull__ the changes as appropriate

### 2. Good Stopping Point or Done for the Day: Commit and Push

* __Commit__ every time you hit a small milestone.
* __Push__ To keep your code safe, do this at the end of the day.  Do this as 
often as appropriate.  
    * Lots of changes? __Push__ and get a fresh cup of coffee.  
    * Got some complex logic freshly working? __Push__
    * About to start on a new set of changes? __Commit__ what you have so far and __Push__

### 3. Finished the Task, Story, or Bug Fix?

1. Submit a Pull request to bring your branch's work into __dev__
1. Request a code review
1. When code review is complete, merge branch to __dev__
1. Delete the branch



[branching]: https://github.com/FD-Corporate-IT-Systems/edw_Data_Warehouse_2019/wiki/Branching-Strategy
