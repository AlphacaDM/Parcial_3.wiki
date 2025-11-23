classDiagram
    class User {
        +string id
        +string name
        +string email
        +string password
    }

    class Task {
        +string id
        +string title
        +string description
        +boolean completed
        +string userId
    }

    class DatabaseHandler {
        -string usersFile
        -string tasksFile
        +getUsers() User[]
        +getTasks() Task[]
        +saveUsers(User[]) void
        +saveTasks(Task[]) void
    }

    class UserController {
        +getAllUsers(req, res)
        +getUserById(req, res)
        +createUser(req, res)
        +updateUser(req, res)
        +deleteUser(req, res)
    }

    class TaskController {
        +getAllTasks(req, res)
        +getTaskById(req, res)
        +getTasksByUser(req, res)
        +createTask(req, res)
        +updateTask(req, res)
        +deleteTask(req, res)
    }

    class UserRoutes {
        +configure(app) void
    }

    class TaskRoutes {
        +configure(app) void
    }

    %% Relaciones
    UserController --> User : "usa"
    TaskController --> Task : "usa"
    UserController --> DatabaseHandler : "accede"
    TaskController --> DatabaseHandler : "accede"
    Task --> User : "pertenece a > userId"
    UserRoutes --> UserController : "llama"
    TaskRoutes --> TaskController : "llama"
