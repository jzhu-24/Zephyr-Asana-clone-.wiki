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
  * `Splash`
  * `SessionForm`
* `/login`
  * `Splash`
  * `SessionForm`
* `/:workdspaceId`
  * `ProjectIndex`
    * `ProjectIndexItem`
* `/:workdspaceId/:projectId`
  * `ProjectShow`
    * `ColumnIndex`
      * `ColumnIndexItem`
        * `TaskIndex`
          * `TaskIndexItem`
* `/:workdspaceId/:projectId/:taskId`
  * `TaskShow`
  * `StoryIndex`
    * `StoryIndexItem`