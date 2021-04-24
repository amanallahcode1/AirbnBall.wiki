[dbSchema](https://dbdiagram.io/embed/60848c61b29a09603d11fbf3)

## users

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| full_name   | string    | not null, unique     |
| email       | string    | not null, unique     |
| hPassword   | string    | not null, unique     |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |

## spots

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| title       | string    | not null             |
| address     | string    | not null             |
| city        | string    | not null             |
| description | text      | not null             |
| price       | integer   | not null             |
| lat         | float     | not null             |
| lng         | float     | not null             |
| userId      | integer   | not null, fk         |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |
*  userId references users table

## bookings

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| startDate   | datetime  | not null             |
| endDate     | datetime  | not null             |
| userId      | integer   | not null, fk         |
| spotId      | integer   | not null, fk         |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |
*  userId references users table
*  spotId references spots table

## spots

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| title       | string    | not null             |
| address     | string    | not null             |
| city        | string    | not null             |
| description | text      | not null             |
| price       | integer   | not null             |
| lat         | float     | not null             |
| lng         | float     | not null             |
| userId      | integer   | not null, fk         |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |
*  userId references users table
