# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `images`
+ `GET /api/images` - returns relevant images (filtered by `data`/`params`)
+ `GET /api/images/:id` - returns image
+ `POST /api/images` - creates a image
+ `PATCH /api/images/:id` - edit a image
+ `DELETE /api/images/:id` - remove a image

### `likes`
+ `POST /api/images/:image_id/likes` - like a image
+ `DELETE /api/images/:image_id/likes` - unlike a image

### `follows`
+ `POST /api/users/:user_id/likes` - follow a user
+ `DELETE /api/users/:user_id/likes` - unfollow a user

### `comments`
+ `GET /api/comments` - returns relevant comments (filtered by `data`/`params`)
+ `POST /api/comments` - creates a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

Note: likes does not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](sample-state).

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/feed` - image feed, homepage
+ `/users/:userId` - user profile
+ `/images/new` - create a image
+ `/images/:imageId` - image show (modal)
+ `/images/:imageId/edit` - update a image
+ `/comments/new` - create a comment
+ `/comments/:commentId/edit` - update a comment