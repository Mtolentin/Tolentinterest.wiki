# `users`

|   Name          | Datatype | Details                                  |
|-----------------|----------|------------------------------------------|
| id              | integer  | not null, primary key                    |
| username        | string   | not null, indexed, unique                |
| password_digest | string   | not null                                 |
| created_at      | datetime | not null                                 |
| updated_at      | datetime | not null                                 |

* index on `username, unique: true

# `shelves`

| **Name**        | **Datatype** | **Details**                          |
|-----------------|----------|------------------------------------------|
| id              | integer  | not null, primary key                    |
| user_id         | integer  | not null, foreign key                    |
| name            | string   | not null                                 |
| about           | text     | The board's description                  |
| created_at      | datetime | null: false                              |
| updated_at      | datetime | null: false                              |

* `user_id` references users
* index on `user_id`

# `tins`

| **Name**        | **Datatype** | **Details**                          |
|-----------------|----------|------------------------------------------|
| id              | integer  | not null, primary key                    |
| shelf_id        | integer  | not null, add_index                      |
| title           | string   | not null                                 |
| about           | text     | The Tin's Description                    |
| created_at      | datetime | null: false                              |
| updated_at      | datetime | null: false                              |

* `shelf_id`

# Canns Table (Followings)

| Column Name | Datatype | Details                             |
|-------------|----------|-------------------------------------|
| id          | integer  | null: false, primary key            |
| canner_id   | integer  | null: false, foreign_key, add_index |
| canned_id   | integer  | null: false, foreign_key, add_index |
| created_at  | datetime | null: false                         |
| updated_at  | datetime | null: false                         |

# Labels Table (Comments)

| Column Name | Datatype | Details                             |
|-------------|----------|-------------------------------------|
| id          | integer  | null: false, primary key            |
| user_id     | integer  | null: false, foreign_key, add_index |
| tin_id      | integer  | null: false, foreign_key, add_index |
| comment     | text     | null: false                         |
| created_at  | datetime | null: false                         |
| updated_at  | datetime | null: false                         |