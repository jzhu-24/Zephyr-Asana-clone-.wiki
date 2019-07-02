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
* `GET /api/workspaces/` - returns relevant workspaces
* `GET /api/workspaces/:id` - returns a workspace
* `POST /api/workspaces` - creates a workspace
* `PATCH /api/workspaces/:id` - edits a workspace
* `DELETE /api/workspaces/:id` - deletes a workspace

### `projects`
* `GET /api/workspaces/:workspace_id/projects` - returns relevant projects (filtered by `data`/`params`)
* `GET /api/projects/:id` - returns a project
* `POST /api/workspaces/:workspace_id/projects` - creates a project
* `PATCH /api/projects/:id` - edits a project
* `DELETE /api/projects/:id` - deletes a project

### `columns`
* `GET /api/workspaces/:workspace_id/projects/:project_id/columns` - returns relevant columns
* `GET /api/columns/:id` - returns a workspace
* `POST /api/workspaces/:workspace_id/projects/:project_id/columns` - creates a column
* `PATCH /api/columns/:id` - edits a column
* `DELETE /api/columns/:id` - deletes a column

### `tasks`
* `GET /api/workspaces/:workspace_id/projects/:project_id/columns/:column_id/tasks` - returns relevant tasks
* `GET /api/tasks/:id` - returns a task
* `POST /api/workspaces/:workspace_id/projects/:project_id/columns/:column_id/tasks` - creates a task
* `PATCH /api/tasks/:id` - edits a task
* `DELETE /api/tasks/:id` - deletes a task