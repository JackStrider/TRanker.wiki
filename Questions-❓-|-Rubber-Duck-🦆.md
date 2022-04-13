# Questions
## Firebase Questions

## Agile Questions

* When implementing agile practices, will I need to focus more on backlogging issues or improving functionality?
  * Will improving functionality comes from dealing with the backlog?


## Random
* Does Twilio have a use in my app?

* Since the scope of my app is small and agile seems like it becomes more useful the larger the project gets, how can I best utilize such an efficient practice? 
***
# The Duck 🦆

## Ranked tasks

I am unable to update a group of records all at once.

* Order of operation: 
  * (User pushes "Create" button)
  * If user is making the task from the main menu (if the user is making a new task from the main menu, they will need to select which list it will be on)
    * True: 
      * Set page variable newTaskToShiftIntoList equal to values set on page. (listItIsOn value is set by a dropdown menu.)
      * Get all user tasks where listItIsOn matches the value on the dropdown, userID matches UDI, and rank them by taskRank.
    * False: 
      * Set page variable equal to values set on page. (listItIsOn value is set by CurrentlyViewedTaskList.)
      * Get all user tasks where listItIsOn matches the value of CurrentlyViewedTaskList, userID matches UDI, and rank them by taskRank.
  * Map all entries gotten from second operation of if statement and set them to hollow page variable newTaskToShiftIntoList
  * Shift tasksOnSelectedListRanked and inset newTaskToShiftIntoList where its rank is set to.

From there, how do I then push the entire list and overwrite all entires altered/add the new entry???