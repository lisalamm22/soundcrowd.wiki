## Frontend Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/songs`
  + `SongIndex`
    + `SongIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `SongIndex`
    + `SongIndexItem`
+ `/songs/new`
  + `SongForm`
+ `/songs/:songId`
  + `SongShow`
  + `CommentIndex`
    + `CommentIndexItem`
+ `/songs/:songId/edit`
  + `SongForm`
