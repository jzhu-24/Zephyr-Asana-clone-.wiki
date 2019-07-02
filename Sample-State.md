```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Julian",
        lastName: "Zhu",
        favoritedProjects: [1, 2],
        imgUrl: <url>
      },
    },
    workspaces: {
      1: {
        id: 1,
        name: "Engineering",
        projects: [1, 2],
        users: [1, 2, 4, 6, 9]
      },
    },
    projects: {
      1: {
        id: 1,
        name: "Azhusa Full Stack Project",
        description: "Project plan for a/A Full Stack Project - Asana clone",
        ownerId: 1,
        color: "Pink",
        view: "Board",
        columns: []
      },
      2: {
        id: 2,
        name: "Falcon Training",
        description: "Project plan to be as good as Wizzrobe",
        ownerId: 1,
        color: "Blue",
        columns: [1, 2, 3]
      },
      3: {
        id: 3,
        name: "Marth Training",
        description: "Project plan to be as good as Zain",
        ownerId: 1,
        color: "Red",
        columns: []
      },
    },
    columns: {
      1: {
         id: 1,
         name: "Planning",
         project_id: "2",
         tasks: [1, 2, 3]
      },
      2: {
         id: 2,
         name: "In-progress",
         projectId: "2",
         tasks: [5, 6, 7]
      },
      3: {
         id: 3,
         name: "Completed",
         projectId: "2",
         tasks: [8, 9, 10]
      },         
    }
    tasks: {
      1: {
        id: 1,
        name: "Improve at tech chasing",
        description: "Improve at tech chasing so that opponents are less willing to take risks in neutral",
        creatorId: 1,
        ownerId: 1,
        projectId: 2,
        columnId: 1,
        parentId: null,
        subtask: false,
        subtasks: [],
        completed: true,
        dueDate: <date>,
      },
      2: {
        id: 2,
        name: "Practice reaction tech chasing on a 20XX Falco cpu",
        description: null,
        creatorId: 1,
        ownerId: 1,
        projectId: 2,
        columnId: 2,
        parentId: 1,
        subtask: false,
        subtasks: [],
        completed: false,
        dueDate: <date>,
      },
    },
    comments: {
      1: {
        id: 1,
        taskId: 1,
        authorId: 1,
        content: "Should I work on edgeguarding first?",
        timestamp: <datetime>,
        story: false,
        likes: [1, 3, 5]
      },
      2: {
        id: 2,
        taskId: 1,
        authorId: 2,
        content: "I think reaction tech chasing is the way to go.",
        timestamp: <datetime>,
        story: false,
        likes: [1]
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password."],
    taskForm: ["Task name cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```