### Users

| column name       | data type | details                        |   |   |
|-------------------|-----------|--------------------------------|---|---|
| `id`              | integer   | not null, primary key          |   |   |
| `email`           | string    | not null, indexed, unique      |   |   |
| `first name`      | string    | not null, indexed              |   |   |
| `last name`       | string    | not null, indexed              |   |   |
| `password_digest` | string    | not null                       |   |   |
| `session_token`   | string    | not null, indexed, unique      |   |   |
| `grad_yr`         | string    | not null, indexed, unique      |   |   |
| `school_id   `    | date      | foreign key, indexed           |   |   |
| `created_at`      | datetime  | not null                       |   |   |
| `updated_at`      | datetime  | not null                       |   |   |

+ index on `email, unique: true`
+ index on `name`
+ index on `session_token, unique: true`

// Index on foreign keys and columns frquently searched by

### Student Reviews

| column name  | data type | details                                     |   |   |
|--------------|-----------|---------------------------------------------|---|---|
| `id`         | integer   | not null, primary key                       |   |   |
| `body`       | text      | not null, limit: 500                        |   |   |
| `quality`    | float     | not null, range from 0.0 - 5.0, inclusive   |   |   |
| `class`      | string    | not null                                    |   |   |
| `grade`      | string    | not null, must come from an array of values |   |   |
| `author_id`  | integer   | not null, foreign_key, indexed              |   |   |
| `student_id` | integer   | not null, foreign_key, indexed              |   |   |
| `school_id`  | integer   | not null, foreign_key, indexed              |   |   |
| `created_at` | datetime  | not null                                    |   |   |
| `updated_at` | datetime  | not null                                    |   |   |

+ index on `author_id`
+ index on `student_id`
+ limit number of characters on `body`
+ limit value on `quality`, must be a number from 0.0 to 5.0 inclusive
+ grade must be a value from an array of strings

// The quality will be a float from 0.0 to 5.0 with precision no less or more than 0.1, might use drop down on the form
// The grade must be a value from an array of strings, will use drop down on the form ["A+", "A", "A-", "B+", "Rather not say", "pending", etc.]

### Likes

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `type`      | boolean   | not null                       |
| `liker_id`  | integer   | not null, foreign key, indexed |
| `review_id` | integer   | not null, foreign key, indexed |

+ index on `liker_id`
+ index on `review_id`
+ make like_id and review_id combination unique (no professor can like the same review more than once.)
+ `type` is a boolean, true for like, false for dislike
// a user cannot like or disklike their own reviews

### Schools

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `city_state` | string    | not null              |
| `website`    | string    | not null              |

+ index on `name`

// index on frequently searched by

### School Ratings

| column name  | data type | details                          |
|--------------|-----------|----------------------------------|
| `id`         | integer   | not null, primary key            |
| `internet`   | integer   | not null, range: 0 - 5 inclusive |
| `facilities` | integer   | not null, range: 0 - 5 inclusive |
| `pay`        | integer   | not null, range: 0 - 5 inclusive |
| `mgmt`       | integer   | not null, range: 0 - 5 inclusive |
| `location`   | integer   | not null, range: 0 - 5 inclusive |
| `food`       | integer   | not null, range: 0 - 5 inclusive |
| `safety`     | integer   | not null, range: 0 - 5 inclusive |
| `comment`    | text      | limit: 350                       |
| `rater_id`   | integer   | not null, foreign key, indexed   |
| `school_id`  | integer   | not null, foreign key, indexed   |

+ index on `rater_id`
+ index on `school_id`

// index on foreign keys

### Students

| column name  | data type | details                                      |
|--------------|-----------|----------------------------------------------|
| `id`         | integer   | not null, primary key                        |
| `name`       | string    | not null, indexed                            |
| `avg_rating` | float     | not null, range: 0 - 5 inclusive             |
| `avg_grade`  | string    | in: ["A+", "A", "A-", "B+", "B", "B-", etc.] |
| `school_id`  | integer   | not null, foreign key, indexed               |

+ index on name
+ index on school_id

## Prof Saves

| column name     | data type | details                                      |
|-----------------|-----------|----------------------------------------------|
| `id`            | integer   | not null, primary key                        |
| `saver_id`      | string    | not null, indexed, foreign_key               |
| `prof_saved_id` | float     | not null, indexed, foreign_key               |
| `created_at`    | datetime  | not null                                     |
| `updated_at`    | datetime  | not null                                     |

// indices on frequently searched by and foreign keys