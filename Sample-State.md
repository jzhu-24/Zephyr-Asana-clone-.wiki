```json
{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: "Julian",
        last_name: "Zhu",
        favorited_projects: [1, 2],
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
        owner_id: 1,
        color: "Pink",
        view: "Board",
        columns: [1, 2, 4],
        tasks: [1, 2, 4, 8, 9]
      },
      2: {
        id: 2,
        name: "Falcon Training",
        description: "Project plan to be as good as Wizzrobe",
        owner_id: 1,
        color: "Blue",
      },
      3: {
        id: 3,
        name: "Marth Training",
        description: "Project plan to be as good as Zain",
        owner_id: 1,
        color: "Red",
      },
    },
    columns: {
      1: {
         id: 1,
         name: "Planning",
         project_id: "2",
         order: "1"
      },
      2: {
         id: 2,
         name: "In-progress",
         project_id: "2",
         order: "2"
      },
      3: {
         id: 3,
         name: "Completed",
         project_id: "2",
         order: "3"
      },         
    }
    tasks: {
      1: {
        id: 1,
        name: "Improve at tech chasing",
        description: "Improve at tech chasing so that opponents are less willing to take risks in neutral",
        creator_id: 1,
        owner_id: 1,
        project_id: 2,
        column_id: 1,
        parent_id: null,
        order: 1,
        type: "task",
        completed: true,
        due_date: <date>,
      },
      2: {
        id: 2,
        name: "Practice reaction tech chasing on a 20XX Falco cpu",
        description: null,
        creator_id: 1,
        owner_id: 1,
        project_id: 2,
        column_id: 2,
        parent_id: 1,
        order: 1,
        type: "task",
        completed: false,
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