# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `projects`

| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| name        | string     | not null, indexed, unique      |
| description | text       | not null                       |
| author_id   | integer    | not null, indexed, foreign key |
| owner_id    | integer    | not null, indexed, foreign key |
| color       | string     | not null, indexed (?)          |
| type        | string     | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

## `tasks`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| name        | string     | not null                       |
| description | text       | not null                       |
| author_id   | integer    | not null, indexed, foreign key |
| owner_id    | integer    | not null, indexed, foreign key |
| project_id  | integer    | not null, indexed, foreign key |
| type        | string     | not null                       |
| completed   | boolean    | not null                       |
| order       | integer    | not null                       |
| due_date    | date       | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

## `subtasks`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| description | text       | not null                       |
| author_id   | integer    | not null, indexed, foreign key |
| owner_id    | integer    | not null, indexed, foreign key |
| type        | string     | not null                       |
| task_id     | integer    | not null, indexed, foreign key |
| completed   | boolean    | not null                       |
| order       | integer    | not null                       |
| due_date    | date       | not null                       |

## `stories`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| task_id     | integer    | not null, indexed, foreign key |
| author_id   | integer    | not null, indexed, foreign key |
| content     | string     | not null                       |
| timestamp   | datetime   | not null                       |
| type        | string     | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

## `comments`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| task_id     | integer    | not null, indexed, foreign key |
| author_id   | integer    | not null, indexed, foreign key |
| content     | string     | not null                       |
| timestamp   | datetime   | not null                       |
| type        | string     | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

## `commentLikes`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| comment_id  | integer    | not null, indexed, foreign key |
| user_id     | string     | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |