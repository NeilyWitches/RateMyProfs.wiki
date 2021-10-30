### `users`

| **column name**   | **data type** | **details**                    |   |   |
|-------------------|---------------|--------------------------------|---|---|
| `id`              | integer       | not null, primary key          |   |   |
| `email`           | string        | not null, indexed, unique      |   |   |
| `first_name`      | string        | not null, indexed              |   |   |
| `last_name`       | string        | not null, indexed              |   |   |
| `password_digest` | string        |                                |   |   |
| `session_token`   | string        | not null, indexed              |   |   |
| `grad_yr`         | integer       | range from 1990 - 3 + curr_yr  |   |   |
| `school_id`       | date          | foreign key, indexed           |   |   |
| `prof_id`         | date          | foreign key, indexed           |   |   |
| `created_at`      | datetime      | not null                       |   |   |
| `updated_at`      | datetime      | not null                       |   |   |

+ index on `email, session_token, unique: true`
+ index on `first_name`, `last_name`, `school_id`, `prof_id`, `prof_save_id`
+ `school_id` points to `schools` table
+ `prof_id` points to `profs` table, only users signed in as profs will have prof_id, it cannot be null if they sign in as a prof, and it can only be one of an existing prof_id already in the database

// Index on foreign keys and columns frquently searched by

### `prof_reviews`

| **column name** | **data type** | **details**                                     |   |   |
|-----------------|---------------|-------------------------------------------------|---|---|
| `id`            | integer       | not null, primary key                           |   |   |
| `body`          | text          | not null, limit: 350                            |   |   |
| `quality`       | float         | not null, range from 0.0 - 5.0, inclusive       |   |   |
| `difficulty`    | float         | not null, range from 0.0 - 5.0, inclusive       |   |   |
| `class`         | string        | not null                                        |   |   |
| `grade`         | string        | must come from an array of values               |   |   |
| `tag1`          | string        | must come from an array of values               |   |   |
| `tag2`          | string        | must come from an array of values               |   |   |
| `tag3`          | string        | must come from an array of values               |   |   |
| `take_again`    | boolen        | not null                                        |   |   |
| `for_credit`    | boolen        | not null                                        |   |   |
| `txt_book`      | boolen        | not null                                        |   |   |
| `attendance`    | boolen        |                                                 |   |   |
| `author_id`     | integer       |                                                 |   |   |
| `prof_id`       | integer       | not null, foreign_key, indexed                  |   |   |
| `created_at`    | datetime      | not null                                        |   |   |
| `updated_at`    | datetime      | not null                                        |   |   |

+ index on `author_id`
+ index on `student_id`
+ limit number of characters on `body`
+ limit value on `quality`, must be a number from 0.0 to 5.0 inclusive
+ grade must be a value from an array of strings
+ take_again, for_credit, and txt_book is a boolean, true for yes and false for no
+ attendance is a boolean, true for mandatory false for not mandatory
+ may choose 0 - 3 tags
+ author_id is optional since prof_reviews are anonymous can be created by any user logged in or not
+ `author_id` points to `users` table
+ `school_id` poitns to `schools` table
+ `tag1 != tag2 != tag3 && tag1 != tag3`

// The quality will be a float from 0.0 to 5.0 with precision no less or more than 0.1, might use drop down on the form
// The grade must be a value from an array of strings, will use drop down on the form ["A+", "A", "A-", "B+", "Rather not say", "pending", etc.]

### `likes`

| **column name** | **data type** | **details**                        |
|-----------------|---------------|------------------------------------|
| `id`            | integer       | not null, primary key              |
| `type`          | boolean       | not null                           |
| `liker_id`      | integer       | not null, foreign key, indexed     |
| `review_id`     | integer       | not null, foreign key, indexed     |
| `created_at`    | datetime      | not null                           |
| `updated_at`    | datetime      | not null                           |

+ index on `liker_id`
+ index on `review_id`
+ make like_id and review_id combination unique (no professor can like the same review more than once.)
+ `type` is a boolean, true for like, false for dislike
+ `liker_id` points to `users` table
+ `review_id` points to `prof_reviews` table

// a user cannot like or disklike their own reviews

### `schools`

| **column name**  | **data type** | **details**               |
|------------------|---------------|---------------------------|
| `id`             | integer       | not null, primary key     |
| `name`           | string        | not null, indexed         |
| `city_state`     | string        | not null                  |
| `website`        | string        | not null                  |
| `created_at`     | datetime      | not null                  |
| `updated_at`     | datetime      | not null                  |

+ index on `name`

// index on frequently searched by

### `school_ratings`

| **column name**      | **data type** | **details**                 |
|------------------|-----------|-------------------------------------|
| `id`             | integer   | not null, primary key               |
| `internet`       | integer   | not null, range: 0 - 5 inclusive    |
| `facilities`     | integer   | not null, range: 0 - 5 inclusive    |
| `reputation`     | integer   | not null, range: 0 - 5 inclusive    |
| `opportunitites` | integer   | not null, range: 0 - 5 inclusive    |
| `location`       | integer   | not null, range: 0 - 5 inclusive    |
| `food`           | integer   | not null, range: 0 - 5 inclusive    |
| `clubs`          | integer   | not null, range: 0 - 5 inclusive    |
| `social`         | integer   | not null, range: 0 - 5 inclusive    |
| `happiness`      | integer   | not null, range: 0 - 5 inclusive    |
| `grad_yr`        | integer   | not null, range: 1990 - 3 + curr_yr |
| `comment`        | text      | not null, limit: 350                |
| `rater_id`       | integer   | not null, foreign key, indexed      |
| `school_id`      | integer   | not null, foreign key, indexed      |
| `created_at`     | datetime  | not null                            |
| `updated_at`     | datetime  | not null                            |

+ index on `rater_id`
+ index on `school_id`
+ `rater_id` points to `users` table
+ `school_id` points to `schools` table

// index on foreign keys

### `profs`

| **column name**  | **data type** | **details**                                  |
|------------------|---------------|----------------------------------------------|
| `id`             | integer       | not null, primary key                        |
| `first_name`     | string        | not null, indexed                            |
| `last_name`      | string        | not null, indexed                            |
| `subject`        | float         | not null, range: 0 - 5 inclusive             |
| `school_id`      | integer       | not null, foreign key, indexed               |
| `created_at`     | datetime      | not null                                     |
| `updated_at`     | datetime      | not null                                     |

+ index on `first_name`
+ index on `last_name`
+ index on `school_id`
+ `school_id` points to `schools` table

## `prof_saves`

| **column name** | **data type** | **details**                                  |
|-----------------|---------------|----------------------------------------------|
| `id`            | integer       | not null, primary key                        |
| `saver_id`      | string        | not null, indexed, foreign_key               |
| `prof_saved_id` | float         | not null, indexed, foreign_key               |
| `created_at`    | datetime      | not null                                     |
| `updated_at`    | datetime      | not null                                     |

+ `saver_id` points to `users` table
+ `prof_saved_id` points to `profs` table

// indices on frequently searched by and foreign keys