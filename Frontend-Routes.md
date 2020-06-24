### Frontend Routes

The Site components are organized according to the following:

* `Root`
  * `App`
    * `NavBar`
    * `'Main'`
    * `Footer` (Bonus)

The following routes from `/frontend/components/app.jsx` will render components in `'Main'`:

* `/`
  * `NewSessionForm`

* `/feed`
  * `FeedIndex`
    * `FeedIndexItem`

* `/users/:id`
  * `ProfileComponent`
  * `ShelvesIndex`
    * `ShelfComponent`

* `/shelves/:new`
  * `ShelfForm`

* `/shelves/:id`
  * `ShelfComponent`
    * `ShelfIndexItem`

* `/shelves/:id/edit`
  * `ShelfForm`

* `/tins/new`
  * `TinForm`

* `/tins/:id`
  * `TinShow` 