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
| name        | string     | not null                       |
| description | text       |                                |
| creator_id  | integer    | not null, indexed, foreign key |
| owner_id    | integer    | indexed, foreign key           |
| workspace_id| integer    | indexed, foreign key           |
| color       | string     | default: "red"                 |
| view        | string     | default: "board"               |
| columns     | array      | default: []                    |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `creator_id` and `owner_id` reference `users`
* `workspace_id` reference `workspaces`
* index on `name, unique: true`
* index on `creator_id`
* index on `owner_id`
* `color` represents _project_ _color_ _display_
* `view` represents _list_ or _board_ view
* `columns` include an array of unique `columns`

## `columns`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| name        | string     | not null                       |
| project_id  | integer    | not null, indexed, foreign key |
| tasks       | array      |                                |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `project_id` references `projects`
* index on `project_id`
* `tasks` include an array of unique `tasks`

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
| subtask     | boolean    | not null                       |
| subtasks    | array      |                                |
| completed   | boolean    | not null                       |
| due_date    | date       |                                |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `creator_id` and `owner_id` reference `users`
* `project_id` references `projects`
* `parent_id` references `tasks` (for subtasks)
* `column_id` references `tasks` (for column + task organization)
* `subtasks` include an array of unique `subtasks`
* index on `creator_id`
* index on `owner_id`
* index on `project_id`
* index on `column_id`
* index on `parent_id`


## `workspaces`

| column name | datat type | details                   |
|-------------|------------|---------------------------|
| id          | integer    | not null, primary key     |
| name        | string     | not null, indexed, unique |
| created_at  | datetime   | not null                  |
| updated_at  | datetime   | not null                  |

## `workspace_projects`

| column name  | datat type | details                         |
|--------------|------------|---------------------------------|
| id           | integer    | not null, primary key           |
| workspace_id | integer    | not null, indexed, foreign key  |
| project_id   | integer    | not null, indexed, foreign key  |
| created_at   | datetime   | not null                        |
| updated_at   | datetime   | not null                        |

* `workspace_id` references `workspaces`
* `project_id` references `projects`
* index on `[:workspace_id, :project_id], unique: true`

## `workspace_users`

| column name  | datat type | details                         |
|--------------|------------|---------------------------------|
| id           | integer    | not null, primary key           |
| workspace_id | integer    | not null, indexed, foreign key  |
| user_id      | integer    | not null, indexed, foreign key  |
| created_at   | datetime   | not null                        |
| updated_at   | datetime   | not null                        |

* `workspace_id` references `workspaces`
* `user_id` references `users`
* index on `[:workspace_id, :user_id], unique: true`
* index on `:user_id`

## `stories`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| task_id     | integer    | not null, indexed, foreign key |
| author_id   | integer    | not null, indexed, foreign key |
| content     | string     | not null                       |
| story       | boolean    | not null                       |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `author_id` references `users`
* index on `task_id`
* index on `author_id`
* `story` indicates if `story` is a `story` or `comment`

## `project_favorites`

| column name | datat type | details                        |
|-------------|------------|--------------------------------|
| id          | integer    | not null, primary key          |
| project_id  | integer    | not null, indexed, foreign key |
| user_id     | integer    | not null, indexed, foreign key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

* `project_id` references `projects`
* `user_id` references `users`
* index on `[:project_id, :user_id], unique: true`

## `comment_likes`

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