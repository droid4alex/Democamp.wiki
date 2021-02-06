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
+ `GET /api/projects` - returns relevant projects (filtered by `data`/`params`)
+ `GET /api/projects/:id` - returns a specific project
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - edit a project
+ `DELETE /api/projects/:id` - remove a project

### `todos`
+ `GET /api/todos` - returns relevant todos (filtered by `data`/`params`)
+ `GET /api/todos/:id` - returns todo
+ `POST /api/todos` - creates a todo
+ `PATCH /api/todos/:id` - edit a todo
+ `DELETE /api/todos/:id` - remove a todo

### `messages`
+ `GET /api/messages` - returns relevant messages(filtered by `data`/`params`)
+ `GET /api/messages/:id` - returns message
+ `POST /api/messages` - creates a message
+ `PATCH /api/messages/:id` - edit a message
+ `DELETE /api/messages/:id` - remove a message

### `replies`
+ `GET /api/replies` - returns relevant replies (filtered by `data`/`params`)
+ `GET /api/replies/:id` - returns reply
+ `POST /api/replies` - creates a reply