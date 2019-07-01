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

### `workspaces`
* `POST /api/workspaces` - creates a workspace
* `PATCH /api/workspaces/:id` - edits a workspace
* `DELETE /api/workspaces/:id` - deletes a workspace

### `projects`
* `GET /api/workspaces/projects` - returns relevant projects (filtered by `data`/`params`)
* `GET /api/workspaces/projects/:id` - returns a project
* `POST /api/workspaces/projects` - creates a project
* `PATCH /api/workspaces/projects/:id` - edits a project
* `DELETE /api/workspaces/projects/:id` - deletes a project

### `columns`
* `POST /api/workspaces/columns` - creates a column
* `PATCH /api/workspaces/columns/:id` - edits a column
* `DELETE /api/workspaces/columns/:id` - deletes a column

### `tasks`
* `POST /api/workspaces/tasks` - creates a task
* `PATCH /api/workspaces/tasks/:id` - edits a task
* `DELETE /api/workspaces/tasks/:id` - deletes a task