| column name       | data type | details                        |   |   |
|-------------------|-----------|--------------------------------|---|---|
| `id`              | integer   | not null, primary key          |   |   |
| `email`           | string    | not null, indexed, unique      |   |   |
| `name`            | string    | not null, indexed              |   |   |
| `password_digest` | string    | not null                       |   |   |
| `session_token`   | string    | not null, indexed, unique      |   |   |
| `school_id`       | integer   | not null, foreign_key, indexed |   |   |
| `date_started`    | date      |                                |   |   |
| `created_at`      | datetime  | not null                       |   |   |
| `updated_at`      | datetime  | not null                       |   |   |

+ index on `email, unique: true`
+ index on `name`
+ index on `session_token, unique: true`
+ index on `school_id`

// Index on foreign keys and columns frquently searched by