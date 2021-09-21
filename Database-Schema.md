# Tables
## Users
| Column Name    | Data type | Details          |
|-----------------|-----------|------------------|
| id              | integer   | not null, pk     |
| username        | string    | not null         |
| email           | string    | not null, unique |
| hashedPassword  | string    | not null         |


## Boards 
|    Column Name   | Data Type | Details      |
|------------------|-----------|--------------|
| id               | integer   | not null, pk |
| name             | string(25)| not null     |
| backgroundUrl    | string    | not null     |


## BoardUsers 
|  Column Name | Data Type | Details      |
|--------------|-----------|--------------|
| id           | integer   | not null, pk |
| userId       | integer   | not null     |
| boardId      | integer   | not null     |
| owner        | boolean   | not null     |
| verified     | boolean   | not null     |
 * `userId` references `Users` table
 * `boardId` references `Boards` table

## StickyNotes 
|  Column Name | Data Type   | Details      |
|--------------|-------------|--------------|
| id           | integer     | not null, pk |
| boardId      | integer     | not null     |
| content      | string(250) |              |
| createdAt    | timestamp   | not null     |
| xPos         | integer     | not null     |
| yPos         | integer     | not null     |
 * `boardId` references `Boards` table

## ToDoLists 
|  Column Name | Data Type | Details      |
|--------------|-----------|--------------|
| id           | integer   | not null, pk |
| boardId      | integer   | not null     |
| name         | string(25)|              |
| createdAt    | timestamp | not null     |
| xPos         | integer   | not null     |
| yPos         | integer   | not null     |
 * `boardId` references `Boards` table

## ToDoListItems 
|  Column Name | Data Type | Details      |
|--------------|-----------|--------------|
| id           | integer   | not null, pk |
| todoListId   | integer   | not null     |
| content      | string(50)| not null     |
| completed    | boolean   | not null     |
 * `todoListId` references `ToDoLists` table


# Image
![r-board database schema](https://github.com/verykenny/r-board/blob/main/planning/r-board.png)