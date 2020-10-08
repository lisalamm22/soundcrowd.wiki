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
+ `GET /api/songs/:song_id` - returns a song page
+ `POST /api/songs` - upload a track
+ `PATCH /api/songs/:song_id` - edit a track and its information
+ `DELETE /api/songs/:song_id` - remove a track 

### `comments`
+ `POST /api/songs/:song_id/comments` - comment on a song
+ `DELETE /api/songs/:song_id/:comment_id` - delete comment
