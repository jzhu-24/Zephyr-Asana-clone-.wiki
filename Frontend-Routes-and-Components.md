Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Header`
    * `Footer`
    * `ProfileComponent`
    * (main component goes here)

The following routes, defined in App, will render components between `NavBar`, `Header` and `Footer`.
* `/`
  * `Splash`
* `/signup`
  * `Splash`
  * `SessionForm`
* `/login`
  * `Splash`
  * `SessionForm`
* `/:workspaceId`
  * `ProjectIndex`
    * `ProjectIndexItem`
* `/:workspaceId/project/new`
  * `ProjectForm`
* `/:workspaceId/:projectId`
  * `ProjectShow`
    * `ColumnIndex`
      * `ColumnIndexItem`
        * `TaskIndex`
          * `TaskIndexItem`
* `/:workspaceId/:projectId/:taskId`
  * `TaskShow`
  * `StoryIndex`
    * `StoryIndexItem`

Flesh out workspace routes