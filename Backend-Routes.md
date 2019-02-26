# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - profile page
* `POST /api/users` - sign up
* `PATCH /api/users/:user_id` - edit profile

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `pins`
* `GET /api/boards/:board_id/pins` - returns relevant pins
* `GET /api/pins/:id` - returns pin
* `POST /api/pins` - create pin
* `PATCH /api/pins/:id` - update pin
* `DELETE /api/pins/:id` - delete pin

### `boards`
* `GET /api/users/:user_id/boards` - returns a users' boards  
* `GET /api/boards/:id` - returns board  
* `POST /api/boards` - create board  
* `PATCH /api/boards/:id` - update board  
* `DELETE /api/boards/:id` - delete board  
 
### `follows`
* `POST /api/users/:user_id/follows` - follow a user  
* `DELETE /api/users/:user_id/follows` - unfollow a user  

### `likes`
* `POST /api/pins/:pin_id/likes` - like a pin
* `DELETE /api/pins/:pin_id/likes` - unlike a pin