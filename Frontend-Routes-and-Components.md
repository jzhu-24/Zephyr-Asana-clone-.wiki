Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Header`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between `NavBar`, `Header` and `Footer`.
* `/`
  * `Splash`
* `/signup`
  * `SessionForm`
* `/login`
  * `SessionForm`
* `/workspaces/new`
  * `WorkspaceForm`
* `/workspaces/new`
  * `ProjectForm`
* `/workspaces/:workdspaceId/edit`
  * `ProjectForm`
* `/workspaces/:workdspaceId/projects/:projectId/edit`
  * `ProjectForm`
* `/workspaces/:workdspaceId/projects`
  * `ProjectIndex`
    * `ProjectIndexItem`
* `/workspaces/:workdspaceId/projects/:projectId`
  * `ProjectShow`
    * `ColumnIndex`
      * `ColumnIndexItem`
        * `TaskIndex`
          * `TaskIndexItem`
* `/workspaces/:workdspaceId/projects/:projectId/tasks/new`
  * `TaskForm`
* `/workspaces/:workdspaceId/projects/:projectId/:taskId/edit`
  * `TaskForm`
* `/workspaces/:workdspaceId/projects/:projectId/:taskId`
  * `TaskShow`
  * `CommentsIndex`
    * `CommentsIndexItem`