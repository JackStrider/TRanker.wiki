## Create An Account

Used when a user wishes to make an account. They input their email and preferred password, then press "create" to create a new account.

## Login Page

The initial page all users will see when starting the app for the first time. Their login credentials will be saved once an account is made and will only need to be inputted again if the user logs out. This page is useful for the NewUser.

## Landing Page

The default starting page for all returning users. It is where the user's main list will be, along with a list of their other to-do lists. New lists can be generated here, along with new tasks for the main list. This page is helpful for both the MultiListUser and SingleListUser. The SingleListUser will have their single list displayed here, cutting out every other page of the app. The MultiListUser will have their most important tasks from across all lists in one place, and a section to view all other lists.

## To-Do List Page

Dedicated to one to-do list. This page will only be helpful for MultiListUsers and will be used when they click on or create a new secondary list. From this page, users can also add tasks from secondary lists to the main list.

## New Task Page

A page that pops up as a window over either the To-Do List Page or Landing Page, depending on whichever called New Task, when the "create" button is pressed to specify details about the new task being added. 

Those details are:

* Name [string]
* Description [string]
* On Primary List [bool]
* Pick a list (optional) [list]