# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - change buying power when assets are bought/sold

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `assets`
* `GET /api/assets` - returns assets based on search bar query
* `GET /api/assets/:ticker` - returns an asset from ticker symbol
* `PATCH /api/assets/:id` - update asset's recent price

### `holdings`
* `POST /api/holdings` - purchase/watch an asset
* `PATCH /api/holdings/:id` - purchase/sell an already watched/owned asset
* `DELETE /api/holdings/:id` - unwatch an asset