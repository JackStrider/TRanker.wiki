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

Ranking a task:
- User enters create a task page
- If the user is coming from a list page, set that as the list to put the task on and hide list selection step
- User enters name
- User enters description 
- User chooses if it will be on their main menu
- (If available) User chooses what list for it to be on
- User chooses if it will be last on the list (Not functional yet)
- (If not last on the list) User chooses what task to put new task above
- Chosen task live updates to page variable, storing it's ID
- User taps create button
- A record request is made using the task chosen to be placed above's id is used to get all of its data
- A records request is made using the list ID of the chosen task to place new task above
- Take retrieved records and order them by rank

VVVVVVVVVV[Need to figure out]VVVVVVVVVVV
- [Maybe did?] Use retrieved record rank to check the sorted retrieved records for any tasks ranked < the task selected to place new task above
- If there are no tasks ranked <, set new task's rank to chosen task to place above's rank minus 0.00001
- If there are tasks ranked <, get next value and set new task's rank to the middle point of chosen task to place above's rank and next in list's rank