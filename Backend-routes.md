# Backend routes

## HTML

* `GET / StaticPagesController#root`

## API endpoints

### `users`

* `POST /api/users` = sign up

### `session`

* `POST /api/session` = log in
* `DELETE /api/session` = log out

### `todos`

* `GET /api/todos` = returns all todos
* `POST /api/todos` = create a todo
* `PUT /api/todos/:id` = update a todo
* `DELETE /api/todos/:id` = destroy a todo

### `steps`

* `GET /api/steps` = returns all steps
* `POST /api/steps` = create a step
* `PUT /api/steps/:id` = update a step
* `DELETE /api/steps/:id` = destroy a step