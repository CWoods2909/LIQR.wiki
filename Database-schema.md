## `Users`
| column name | datatype | details |
| ----------- | -------- | ------- |
| id          | Integer    | not null PK|
| username        | String(30)     | not null, unique  |
| email |  String(256)    | not null, unique  |         
| hashedPassword | string.binary     | not null |
