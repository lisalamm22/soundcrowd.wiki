## Frontend Routes
The following routes, defined in `App`, will render components between `NavBar` and `Playbar`.

+ `/`
  + `Splash`
+ `/songs`
  + `SongIndex`
    + `SongIndexItem`
+ `/users/:user_id`
  + `ProfileComponent`
  + `SongIndex`
    + `SongIndexItem`
+ `/songs/new`
  + `SongForm`
+ `/songs/:song_id`
  + `SongShow`
  + `CommentIndex`
    + `CommentIndexItem`
+ `/songs/:song_id/edit`
  + `SongForm`
