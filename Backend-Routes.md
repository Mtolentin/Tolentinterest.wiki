### HTML
* GET /                   to: StaticPagesController#root



### API Endpoints
## Users
* GET  /api/users/:id     Shows a user's profile and racks
* POST /api/users         Create a new user

## Session
* POST /api/session       Logs in a user
* DELETE /api/session     Logs out a user

## Racks
* GET /api/racks/:id      Shows a rack
* POST /api/racks         Create a new rack
* PATCH /api/racks/:id    Edit a rack
* DELETE /api/boards/:id  Deletes a rack

## Tins
* GET /api/tins/:id       Returns a tin
* POST /api/tins          Creates a tin
* DELETE /api/tins/:id    Removes a tin
* PATCH /api/tins/:id     Edits a tin

## Canns
* POST /api/users/canns   Canns (follows) a user
* DELETE /api/users/canns Uncanns a user
* POST /api/racks/canns   Canns a rack
* DELETE /api/racks/canns Uncanns a user  