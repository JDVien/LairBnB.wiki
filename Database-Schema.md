## `Users`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| firstName   | string    | not null              |
| lastName    | string    | not null              |
| email       | string    | not null, indexed, unique      |
| username    | string    | not null              |
| hashedPassword| string    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* index on `email, unique: true`