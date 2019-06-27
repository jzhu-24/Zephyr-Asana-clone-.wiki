```json
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "poorzhu"
        createdProjects: [1, 2],
        createdTasks: [3, 7, 13],
        imgUrl: <url>
      },
    },
    projects: {
      1: {
        id: 1,
        name: "Azhusa Full Stack Project",
        description: "Project plan for a/A Full Stack Project - Asana clone",
        creator_id: 1,
        owner_id: 1,
        color: "Blue",
        type: "Board",
      },
      2: {
        id: 2,
        name: "Falcon Training",
        description: "Project plan to be as good as Wizzrobe",
        creator_id: 1,
        owner_id: 1,
        color: "Red",
        type: "List",
      },
    },
    tasks: {
      1: {
        id: 1,
        name: "Improve at tech chasing",
        description: "Improve at tech chasing so that opponents are less willing to take risks in neutral",
        creator_id: 1,
        owner_id: 1,
        project_id: 2,
        parent_id: null,
        type: "task",
        completed: false,
        order: 1,
        due_date: <date>,
      },
      2: {
        id: 2,
        name: "Practice reaction tech chasing on a 20XX Falco cpu",
        description: null,
        creator_id: 1,
        owner_id: 1,
        project_id: 2,
        parent_id: 1,
        type: "subtask",
        completed: false,
        order: 1,
        due_date: <date>,
      },
    },
    comments: {
      1: {
        id: 1,
        task_id: 1,
        author_id: 1,
        content: "Question - should I work on edgeguarding first?",
        timestamp: <datetime>,
        type: "comment",
      },
      2: {
        id: 2,
        task_id: 1,
        author_id: 2,
        content: "I think reaction tech chasing is the way to go",
        timestamp: <datetime>,
        type: "comment",
      },
    },
    commentLikes: {
      1: {
        likerId: 1,
        commentId: 2,
      },
      2: {
        likerId: 2,
        commentId: 1,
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
```