# API Routes
## User Session Routes
* `GET /api/session`
Restore the user session

* `POST /api/session`
User log in

* `DELETE /api/session`
User log out


## General User Routes
* `POST /api/users`
User sign up

* `GET /api/users/:id/boards`
Get user whiteboards

* `POST /api/users/:userId/boards/:boardId`
Add user access to board as a BoardUser item

* `PUT /api/users/:userId/boards/:boardId`
Update user access to board as a BoardUser item


## Boards
* `GET /api/boards/:boardId`
Get all board items (sticky notes/todo lists) for a board

* `POST /api/boards`
Create new board

* `PUT /api/boards/:boardId`
Update name and/or background of existing board

* `DELETE /api/boards/:boardId`
Delete existing board

* `POST /api/boards/:boardId/todo_lists`
Create a todo list

* `POST /api/boards/:boardId/sticky_notes`
Create a sticky note


## BoardUsers
* `GET /api/board_users/users/:userId`
Get list of BoardUser items for the user's boards

* `PATCH /api/board_users/:boardUserId`
Update verified state or owner of the BoardUser item

* `DELETE /api/board_users/:boardUserId`
Delete the BoardUser item


## StickyNotes
* `PUT /api/sticky_notes/:stickyNoteId`
Update content or position of a sticky note

* `DELETE /api/sticky_notes/:stickyNoteId`
Delete a sticky note

## ToDoLists


* `PUT /api/todo_lists/:todoListId`
Update name or position of a todo list

* `DELETE /api/todo_lists/:todoListId`
Delete a todo list

* `POST /api/todo_lists/:todoListId/todo_list_items`
Create a todo list item

## ToDoList Items


* `PUT /api/todo_list_items/:todoListItemId`
Update completed state of a todo list item
