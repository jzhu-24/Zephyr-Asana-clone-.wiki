# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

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
| view        | string     | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `creator_id` and `owner_id` reference `users`
* index on `name, unique: true`
* index on `creator_id`
* index on `owner_id`
* `color` represents _project_ _color_ _display_
* `view` represents _list_ or _board_ view

## `columns`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| name        | string     | not null                       |
| project_id  | integer    | not null, indexed, foreign key |
| order       | integer    | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `project_id` references `projects`
* index on `[:project_id, :order], unique: true`
* `order` determines order of `column` within a `project`

## `tasks`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| name        | string     | not null                       |
| description | text       |                                |
| creator_id  | integer    | not null, indexed, foreign key |
| owner_id    | integer    | indexed, foreign key           |
| project_id  | integer    | not null, indexed, foreign key |
| column_id   | integer    | not null, indexed, foreign key |
| parent_id   | integer    | indexed, foreign key           |
| order       | integer    | not null                       |
| type        | string     | not null                       |
| completed   | boolean    | not null                       |
| due_date    | date       |                                |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `creator_id` and `owner_id` reference `users`
* `project_id` references `projects`
* `parent_id` references `tasks` (for subtasks)
* `column_id` references `tasks` (for column + task organization)
* index on `creator_id`
* index on `owner_id`
* index on `project_id`
* index on `[:column_id, :order], unique: true`
* index on `parent_id`
* `order` determines order of `task` within a `column`
* type determines if task is a `task` or `subtask`

## `workspaces`

| column name | datat type | details                   |
|-------------|------------|---------------------------|
| id          | integer    | not null, primary key     |
| name        | string     | not null, indexed, unique |
| created_at  | datetime   | not null                  |
| updated_at  | datetime   | not null                  |

## `workspaceProjects`

| column name  | datat type | details                         |
|--------------|------------|---------------------------------|
| id           | integer    | not null, primary key           |
| workspace_id | integer    | not null, indexed, foreign key  |
| project_id   | integer    | not null, indexed, foreign key  |
| created_at   | datetime   | not null                        |
| updated_at   | datetime   | not null                        |

* `workspace_id`references `workspace`
* `project_id` references `project`
* index on `[:workspace_id, :project_id], unique: true`

## `workspaceUsers`

| column name  | datat type | details                         |
|--------------|------------|---------------------------------|
| id           | integer    | not null, primary key           |
| workspace_id | integer    | not null, indexed, foreign key  |
| user_id      | integer    | not null, indexed, foreign key  |
| created_at   | datetime   | not null                        |
| updated_at   | datetime   | not null                        |

* `workspace_id` references `workspace`
* `user_id` references `user`
* index on `[:workspace_id, :user_id], unique: true`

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

* `author_id` references `users`
* index on `task_id`
* index on `author_id`
* type refers to `story` or `comment`

## `projectFavorites`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| project_id  | integer    | not null, indexed, foreign key |
| user_id     | integer    | not null, indexed, foreign key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `project_id` references `project`
* `user_id` references `user`
* index on `[:project_id, :user_id], unique: true`

## `commentLikes`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| comment_id  | integer    | not null, indexed, foreign key |
| user_id     | string     | not null, indexed, foreign key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `comment_id` references `comments`
* `user_id` references `users`
* index on `[:comment_id, :user_id], unique: true`