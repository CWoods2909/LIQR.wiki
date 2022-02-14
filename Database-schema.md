## `Users`
| column name | datatype | details |
| ----------- | -------- | ------- |
| id          | Integer    | not null PK|
| username        | String(30)     | not null, unique  |
| email |  String(256)    | not null, unique  |         
| hashedPassword | string.binary     | not null |
| createdAt | TimeStamp | not null |
|updatedAt | TimeStamp | not null |


## `Cocktail's`
| column name | datatype | details |
| ----------- | -------- | ------- |
| id          | integer  | not null, PK|
| name        | varchar  | not null, unique |
| liquorType   | varchar | not null|
| userId      | integer  | not null, foreignKey |
| Ingredients | text  | not null |
| Directions | text | not null|
| imgUrl | string | --------- |
| createdAt | TimeStamp | not null |
| updateAt | TimeStamp | not null |
* `userId` references `Users.id` table

## `DrinkList`
| column name | datatype | details |
| ----------- | -------- | ------- |
| id          | integer    | not null, primary key |
| userId      | integer    | not null, foreign key |
| cocktailId | integer | not null, foreign key|
| createdAt | TimeStamp | not null |
| updateAt | TimeStamp | not null |
* `userId` references `Users.id` table
* `cocktailId` references `cocktails.id` table


