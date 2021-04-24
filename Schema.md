## users

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| full_name   | string    | not null, unique     |
| email       | string    | not null, unique     |
| hPassword   | string    | not null, unique     |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |

## Assets

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| name        | string    | not null             |
| price       | integer   | not null             |
| description | string    | not null             |
| userId      | integer   | not null, fk         |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |
*  userId references users table
