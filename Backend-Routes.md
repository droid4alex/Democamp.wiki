# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns teams and projects for the user
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `projects`
+ `GET /api/projects` - returns relevant projects
+ `GET /api/projects/:id` - returns a specific project
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - edits a project
+ `DELETE /api/projects/:id` - removes a project

### `teams/:id`
+ `GET /api/teams/:id` - returns project team members

### `todos`
+ `GET /api/todos` - returns relevant todos
+ `POST /api/todos` - creates a todo
+ `PATCH /api/todos/:id` - edits a todo
+ `DELETE /api/todos/:id` - removes a todo

### `messages`
+ `GET /api/messages` - returns relevant messages
+ `GET /api/messages/:id` - returns a specific message
+ `POST /api/messages` - creates a message
+ `PATCH /api/messages/:id` - edits a message
+ `DELETE /api/messages/:id` - removes a message

### `replies`
+ `POST /api/replies` - creates a reply
+ `DELETE /api/replies` - removes a reply