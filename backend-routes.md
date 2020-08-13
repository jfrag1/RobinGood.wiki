# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `assets`
* `GET /api/assets` - returns relevant assets
* `GET /api/assets/:id` - returns an asset

### `watches`
* `POST /api/users/:user_id/watches` - watch an asset
* `DELETE /api/watches/:id` - unwatch an asset

### `holdings`
* `POST /api/users/:user_id/holdings` - purchase an asset
* `UPDATE /api/holdings/:id` - purchase more of an asset or sell some of an asset
* `DELETE /api/holdings/:id` - sell all of an asset