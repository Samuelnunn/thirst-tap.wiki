## `Users`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| username    | string    | not null, unique |
| email    | string    | not null, unique |
| firstName    | string    | not null |
| lastName     | string    | not null |
| zipCode    | int    | not null |
| hashedPassword | string | not null |
| profilePhotoUrl | string |  null|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |