# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user profile information 
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `music`
+ `GET /api/songs` - returns relevant songs (filtered by `data`/`params`)
+ `GET /api/songs/:id` - returns a song page
+ `POST /api/songs` - upload a track
+ `PATCH /api/songs/:id` - edit a track and its information
+ `DELETE /api/songs/:id` - remove a track 

### `comments`
+ `POST /api/comments` - comment on a song
+ `DELETE /api/comments/:id` - delete comment
