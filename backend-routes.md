# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up
* `PATCH /api/users/:userId` - change buying power when assets are bought/sold

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `assets`
* `GET /api/users/:user_id/assets` - returns a user's watched/owned assets
* `GET /api/assets` - returns assets based on search bar query
* `GET /api/assets/:id` - returns an asset

### `holdings`
* `POST /api/holdings` - purchase/watch an asset
* `PATCH /api/holdings/:id` - purchase/sell an already watched/owned asset
* `DELETE /api/holdings/:id` - unwatch an asset