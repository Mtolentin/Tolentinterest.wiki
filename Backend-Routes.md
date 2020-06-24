## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET  /api/users/:id`     Shows a user's profile and shelves
* `POST /api/users`         Create a new user

### `session`
* `POST /api/session`       Logs in a user
* `DELETE /api/session`     Logs out a user

### `shelves`
* `GET /api/Shelves/:id`     Shows a shelf
* `POST /api/Shelves`        Create a new shelf
* `PATCH /api/Shelves/:id`   Edit a shelf
* `DELETE /api/Shelves/:id`  Deletes a shelf

### `tins`
* `GET /api/tins/:id`       Returns a tin
* `POST /api/tins`          Creates a tin
* `DELETE /api/tins/:id`    Removes a tin
* `PATCH /api/tins/:id`     Edits a tin

### `canns`
* `POST /api/users/canns`   Canns (follows) a user
* `DELETE /api/users/canns` Uncanns a user
* `POST /api/boards/canns`   Canns a board
* `DELETE /api/boards/canns` Uncanns a board  