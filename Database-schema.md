## `Users`
| column name | datatype | details |
| ----------- | -------- | ------- |
| id          | Integer    | not null PK|
| username        | String(30)     | not null, unique  |
| email |  String(256)    | not null, unique  |         
| hashedPassword | string.binary     | not null |


## `Cocktails`
| column name | datatype | details |
| ----------- | -------- | ------- |
| id          | integer  | not null, PK|
| name        | varchar  | not null, unique |
| userId      | integer  | not null, foreignKey |
| Ingredients | text  | not null |
| Directions | text | not null|
* `userId` references `Users.id` table

## `Cocktail recipes`
| column name | datatype | details |
| ----------- | -------- | ------- |
| id          | integer    | not null, primary key |
| userId      | integer    | not null, foreign key |
| cocktailId      | integer    | not null, foreign key |

* `userId` references `Users.id` table
* `cocktailId` references `cocktails.id` table
