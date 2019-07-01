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
* `/new`
  * `WorkspaceForm`
* `/:workdspaceId/edit`
  * `WorkspaceForm`
* `/:workdspaceId/:projectId/edit`
  * `ProjectForm`
* `/:workdspaceId/projects`
  * `ProjectIndex`
    * `ProjectIndexItem`
* `/:workdspaceId/:projectId`
  * `ProjectShow`
    * `ColumnIndex`
      * `ColumnIndexItem`
        * `TaskIndex`
          * `TaskIndexItem`
* `/:workdspaceId/:projectId/tasks/new`
  * `TaskForm`
* `/:workdspaceId/:projectId/:taskId/edit`
  * `TaskForm`
* `/:workdspaceId/:projectId/:taskId`
  * `TaskShow`
  * `CommentsIndex`
    * `CommentsIndexItem`