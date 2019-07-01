# Frontend Routes and Components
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
* `/projects/new`
  * `ProjectForm`
* `/projects/:projectId/edit`
  * `ProjectForm`
* `/projects`
  * `ProjectIndex`
    * `ProjectIndexItem`
* `/projects/:projectId`
  * `ProjectShow`
    * `ColumnIndex`
      * `ColumnIndexItem`
        * `TaskIndex`
          * `TaskIndexItem`
* `/projects/:projectId/tasks/new`
  * `TaskForm`
* `/projects/:projectId/:taskId/edit`
  * `TaskForm`
* `/projects/:projectId/:taskId`
  * `TaskShow`
  * `CommentsIndex`
    * `CommentsIndexItem`