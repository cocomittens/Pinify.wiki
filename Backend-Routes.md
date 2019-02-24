# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - profile page
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `pins`
* `GET /api/pins` - returns relevant pins
* `GET /api/pins/:id` - returns pin
* `POST /api/pins` - create pin
* `PATCH /api/pins/:id` - update pin
* `DELETE /api/pins/:id` - delete pin
### `boards`
* `GET /api/users/:id/boards` - returns a users' boards  
* `GET /api/users/:id/boards/:id` - returns board  
* `POST /api/users/:id/boards` - create board  
* `PATCH /api/users/:id/boards/:id` - update board  
* `DELETE /api/users/:id/boards/:id` - delete board  

### `pinnedboards`
* `GET /api/boards/:id/pins` - returns a boards' pins
* `POST /api/boards/:id/pins` - add pin to board
* `DELETE /api/boards/:id/pins/:id` - delete pin from board  
 
### `follows`
* `POST /api/users/:id/follows` - follow a user  
* `DELETE /api/users/:id/follows` - unfollow a user  
### `likes`
* `POST /api/pins/:id/likes` - like a pin
* `DELETE /api/pins/:id/likes` - unlike a pin