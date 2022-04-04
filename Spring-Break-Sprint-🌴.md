# ✓ Editing tasks

| As a | I want to | so that I can |
|-|-|-|
| AuthenticatedUser | edit my tasks | change mistakes I made. |

## ✓ Path

✓ Create new page for editing tasks

✓ Set tapping tasks to open new window in model

✓ Create name, description, and rank fields

✓ Set fields default to the tasks current data in those fields

✓ Create save button

✓ Rig button up to send new data to firebase

✓ Close window

# ✓ User specific tasks

| As a | I want to | so that I can |
|-|-|-|
| AuthenticatedUser | see only the tasks I made | use TRanker. |

## ✓ Path

✓ Log user UID on sign in

✓ Filter tasks by UID

✓ Clear log on signout

# Ranking tasks

| As a | I want to | so that I can |
|-|-|-|
| AuthenticatedUser | rank my tasks | put my most important tasks at the top. |

## Path

* Read the length of the list it is being added to
* Increment that number +1 
* Set new task to new number
* Add functionality for user to edit that number
* Shift array to allow the new order desired by the user