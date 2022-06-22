# QA Automation Exam: "TaskBoard"
Exam assignment for the "QA Automation" Course @ SoftUni.
## The "Task Board" System
"Task Board" is a simple information system for managing tasks in a task board. Each task consists of a title + description. Tasks are organized in boards, displayed as columns (sections): **Open, In Progress, Done**. Users can view the task board with the tasks, search for tasks by keyword, view task details, create new tasks and edit existing tasks (and move existing tasks from one board to another).
You are given the **RESTful API** + **Web client app** + **Desktop client app** + **Android mobile app client** for the task board system. 

### Web App Functionality
The "Task Board" Web app supports the following operations:
- Home page (view tasks count + menu): /
- View the boards with tasks: /boards
- Search tasks form: /tasks/search
- Search tasks by keyword: /tasks/search/:keyword
- View task details (by id): /tasks/view/:id
- Add new task (title + description): /tasks/create
- Edit task / move to board: /tasks/edit/:id

### Resetting the App
The app does not have persistent database storage, so you can reset it with a simple restart (stop & start).
- After restart, you will lose all changes and the default sample data will be populated automatically.

### API Endpoints
- GET /api – list all API endpoints
- GET /api/tasks – list all tasks
- GET /api/tasks/:id – returns a task by given id
- GET /api/tasks/search/:keyword – list all tasks matching given keyword
- GET /api/tasks/board/:boardName – list tasks by board name
- POST /api/tasks – create a new task (post a JSON object in the request body, e.g. {"title":"Add Tests", "description":"API + UI tests", "board":"Open"})
- PATCH /api/tasks/:id – edit task by id (send a JSON object in the request body, holding the fields to modify, e.g. {"title":"changed title", "board":"Done"})
- DELETE /api/tasks/:id – delete task by id
- GET /api/boards – list all boards

## 1. TaskBoard RESTful API: Automated API Tests 
Your task is to write automated tests (in C#, Java, JavaScript, or another language) for the above-provided API endpoints. You should implement the following automated tests:
- List the tasks and assert that the first task from the board "Done" has a title "Project skeleton".
- Find tasks by keyword "home" and assert that the first result has a title "Home page".
- Find tasks by keyword "missing{randnum}" and assert that the results are empty.
- Try to create a new task with invalid data, and assert an error is returned.
- Create a new task with valid data, and assert the new task is added and is properly listed on the task board.
## 2. TaskBoard Web App: Automated Selenium UI Tests 
Write Selenium-based automated UI tests for the "TaskBoard" app. You should implement the following automated UI tests:
- List the tasks and assert that the first task from the board "Done" has a title "Project skeleton".
- Find tasks by keyword "home" and assert that the first result has a title "Home page".
- Find tasks by keyword "missing{randnum}" and assert that the results are empty.
- Try to create a new task with invalid data, and assert an error is returned.
- Create a new task with valid data, and assert the new task is added and is properly listed on the task board.
## 3. TaskBoard Mobile App: Automated Appium UI Tests 
Write Appium-based automated mobile UI tests for the "TaskBoard" Android mobile app. Implement the following automated testing scenario:
- Open the app.
- Connect to your backend API service.
- Assert the first listed tasks has a title "Project skeleton".
- Add a new task (with a valid uniquely generated title).
- Search for the new task.
- Assert that the result holds the new task.
## 4. TaskBoard Desktop App: Automated Appium UI Tests 
Write Appium-based automated Windows UI tests for the "TaskBoard" Windows desktop app. Implement the following automated testing scenario:
- Open the app.
- Connect to your backend API service.
- Assert the lists of tasks hold a task with a title "Project skeleton".
- Add a new task (with a valid uniquely generated title).
- Search for the new task.
- Assert that the result holds the new task.