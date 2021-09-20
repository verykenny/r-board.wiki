# API Routes
## User Session Routes
* `GET /api/session`
Restore the user session

* `POST /api/session`
User log in

* `DELETE /api/session`
User log out

* `POST /api/users`
User sign up

* `GET /api/users/:id`
Get user whiteboards

* `GET /api/users/:id/boards`
Get user whiteboards

* `POST /api/users/:userId/board/:boardId`
Add user to board as a BoardUser item





## Boards
* `POST /api/boards`
Create new board

* `PUT /api/boards/:boardId`
Update existing board

* `DELETE /api/boards/:boardId`
Delete existing board





## BoardUsers
* `PUT /api/board_users/:board_userId`
Update verified state of the BoardUser item

* `DELETE /api/board_users/:board_userId`
Delete the BoardUser item


## StickyNotes
* 