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

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `projects`

| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| name        | string     | not null, indexed, unique      |
| description | text       | not null                       |
| creator_id  | integer    | not null, indexed, foreign key |
| owner_id    | integer    | indexed, foreign key           |
| color       | string     | not null                       |
| type        | string     | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* creator_id and owner_id reference `users`
* index on `name, unique: true`
* index on `creator_id`
* index on `owner_id`
* color represents project color display
* type represents "list" or "board" view

## `tasks`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| name        | string     | not null                       |
| description | text       |                                |
| creator_id  | integer    | not null, indexed, foreign key |
| owner_id    | integer    | indexed, foreign key           |
| project_id  | integer    | not null, indexed, foreign key |
| parent_id   | integer    | indexed, foreign key           |
| type        | string     | not null                       |
| completed   | boolean    | not null                       |
| order       | integer    | not null                       |
| due_date    | date       |                                |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* creator_id and owner_id reference `users`
* parent_id references `tasks` (for subtasks)
* index on `creator_id`
* index on `owner_id`
* index on `project_id`
* index on `parent_id`
* type determines if task is a `section` (list view), `column` (board view), `task`, or `subtask` - make separate table?
* order determines order of display (drag and drop?)


## `comments/stories`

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

* `author_id` references `users`
* index on `task_id`
* index on `author_id`
* type refers to `comment` or `story` - make separate table?

## `commentLikes`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| comment_id  | integer    | not null, indexed, foreign key |
| user_id     | string     | not null, indexed, foreign key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* comment_id references `comments`
* user_id references `users`
* index on `[:comment_id, :user_id], unique: true`