# Backend Routes

## HTML
* `GET /StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns list of usernames that belong to the current workspace
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `projects`
* `GET /api/projects` - returns relevant projects (filtered by `data`/`params`)
* `GET /api/projects/:id` - returns a project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edits a project
* `DELETE /api/projects` - deletes a project

### `columns`
* `POST /api/columns` - creates a column
* `PATCH /api/columns/:id` - edits a project
* `DELETE /api/columns/:id` - deletes a project

### `tasks`
* `GET /api/tasks/:id` - returns a task
* `POST /api/tasks` - creates a task
* `PATCH /api/tasks/:id` - edits a task
* `DELETE /api/tasks` - deletes a task
