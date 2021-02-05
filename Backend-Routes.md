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

### `teams`
+ `GET /api/teams` - returns relevant teams (filtered by `data`/`params`)
+ `POST /api/teams` - creates a team
+ `PATCH /api/teams/:id` - edit a team
+ `DELETE /api/teams/:id` - remove a team

### `projects`
+ `GET /api/projects` - returns relevant projects (filtered by `data`/`params`)
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - edit a project
+ `DELETE /api/projects/:id` - remove a project

### `todos`
+ `GET /api/todos` - returns relevant todos (filtered by `data`/`params`)
+ `GET /api/todos/:id` - returns todo
+ `POST /api/todos` - creates a todo
+ `PATCH /api/todos/:id` - edit a todo
+ `DELETE /api/todos/:id` - remove a todo

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `replies`
+ `GET /api/replies` - returns relevant replies (filtered by `data`/`params`)
+ `GET /api/replies/:id` - returns reply
+ `POST /api/replies` - creates a reply