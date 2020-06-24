## `users`

|   Name          | Datatype | Details                                  |
|-----------------|----------|------------------------------------------|
| id              | integer  | not null, primary key                    |
| username        | string   | not null, indexed, unique                |
| password_digest | string   | not null                                 |
| session_token   | string   | not null, indexed, unique                |
| created_at      | datetime | not null                                 |
| updated_at      | datetime | not null                                 |

* index on `username, unique: true`
* index on `session_token, unique true`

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

## `canns`

| Column Name | Datatype | Details                             |
|-------------|----------|-------------------------------------|
| id          | integer  | null: false, primary key            |
| canner_id   | integer  | null: false, foreign_key, add_index |
| canned_id   | integer  | null: false, foreign_key, add_index |
| created_at  | datetime | null: false                         |
| updated_at  | datetime | null: false                         |
