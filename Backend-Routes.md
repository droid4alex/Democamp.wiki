# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `todos`
+ `GET /api/todos` - returns relevant todos (filtered by `data`/`params`)
+ `GET /api/todos/:id` - returns todo
+ `POST /api/todos` - creates a todo
+ `PATCH /api/todos/:id` - edit a todo
+ `DELETE /api/todos/:id` - remove a todo

//TBD: finish writing backend & potential nested backend routes