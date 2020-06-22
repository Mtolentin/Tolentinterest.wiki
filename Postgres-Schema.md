# Users Table

|   Name          | Datatype | Details                                  |
|-----------------|----------|------------------------------------------|
| id              | integer  | null: false, primary key                 |
| username        | string   | null: false, uniqueness: true, add_index |
| first_name      | string   | null: false                              |
| last_name       | string   | null: false, add_index                   |
| email           | string   | null: false, uniqueness: true, add_index |
| about           | text     | on profile page                          |
| age             | integer  | null: false                              |
| gender          | string   | null: false                              |
| language        | string   | null: false                              |
| region          | string   | null: false                              |
| session_token   | string   | null: false, uniqueness: true, add_index |
| password_digest | string   | null: false                              |
| created_at      | datetime | null: false                              |
| updated_at      | datetime | null: false                              |

# Shelves Table (Boards)

| **Name**            | **Datatype** | **Details**                                  |
|-----------------|----------|------------------------------------------|
| id              | integer  | null: false, primary key                 |
| user_id         | integer  | null: false, foreign_key, add_index      |
| name            | string   | null: false                              |
| about           | text     | The board's description                  |
| private         | boolean  | Bonus attribute                          |
| created_at      | datetime | null: false                              |
| updated_at      | datetime | null: false                              |

# Tins Table (Pins)

| **Name**            | **Datatype** | **Details**                                  |
|-----------------|----------|------------------------------------------|
| id              | integer  | null: false, primary key                 |
| user_id         | integer  | null: false, add_index                   |
| title           | string   | null: false                              |
| about           | text     | The Tin's Description                    |
| link            | string   | null: false                              |
| created_at      | datetime | null: false                              |
| updated_at      | datetime | null: false                              |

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