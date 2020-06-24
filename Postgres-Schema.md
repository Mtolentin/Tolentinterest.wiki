## `users`

|   Name          | Datatype | Details                                  |
|-----------------|----------|------------------------------------------|
| id              | integer  | not null, primary key                    |
| username        | string   | not null, indexed, unique                |
| email           | string   | not null, indexed, unique                |
| password_digest | string   | not null                                 |
| session_token   | string   | not null, indexed, unique                |
| created_at      | datetime | not null                                 |
| updated_at      | datetime | not null                                 |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `shelves`

| **Name**        | **Datatype** | **Details**                          |
|-----------------|----------|------------------------------------------|
| id              | integer  | not null, primary key                    |
| author_id       | integer  | not null, foreign key, indexed           |
| name            | string   | not null                                 |
| about           | text     | The board's description                  |
| created_at      | datetime | null: false                              |
| updated_at      | datetime | null: false                              |

* `author_id` references users
* index on `author_id`

## `tins`

| **Name**        | **Datatype** | **Details**                          |
|-----------------|----------|------------------------------------------|
| id              | integer  | not null, primary key                    |
| author_id       | integer  | not null, foreign key, indexed           |
| title           | string   | not null                                 |
| about           | text     | The Tin's Description                    |
| created_at      | datetime | null: false                              |
| updated_at      | datetime | null: false                              |

* `author_id` references users
* index on `author_id`

## `tin_shelves` (joins)

| **Name**        | **Datatype** | **Details**                          |
|-----------------|----------|------------------------------------------|
| id              | integer  | not null, primary key                    |
| tin_id          | integer  | not null, foreign key, indexed           |
| shelf_id        | string   | not null, foreign key, indexed           |
| about           | text     | The Tin's Description                    |
| created_at      | datetime | not null                                 |
| updated_at      | datetime | not null                                 |

* `tin_id` references `tins`
* index on `tin_id`
* `shelf_id` references `shelves`
* index on `shelf_id`

## `canns`

| Column Name | Datatype | Details                             |
|-------------|----------|-------------------------------------|
| id          | integer  | not null, primary key               |
| canner_id   | integer  | not null, foreign key, indexed      |
| canned_id   | integer  | not null, foreign key, indexed      |
| canned_type | string   | not null                            |
| created_at  | datetime | not null                            |
| updated_at  | datetime | not null                            |

* `canner_id` references `users`
* index on `canner_id`
* `canned_id` references `users` and `shelves` by `canned_type`
* index on `canned_id`
