# Backend Routes
## HTML
* `GET/` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user profile and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `channels`
* `GET /api/channels` - returns relevant channels
* `GET /api/channels/:id` - returns channel
* `POST /api/channels` - creates a channel
* `PATCH /api/channels/:id` - edit a channel
* `DELETE /api/channels/:id` - remove a channel
### `messages`
* `GET /api/messages` - returns relevant messages (filtered by `data`/`params`)
* `GET /api/messages/:id` - returns messages
* `POST /api/messages` - creates a messages
* `PATCH /api/messages/:id` - edit a messages
* `DELETE /api/messages/:id` - remove a messages