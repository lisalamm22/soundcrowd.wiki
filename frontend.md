## Frontend Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/music`
  + `SongIndex`
    + `SongIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `SongIndex`
    + `SongIndexItem`
+ `/music/new`
  + `SongForm`
+ `/music/:songId`
  + `SongShow`
  + `CommentIndex`
    + `CommentIndexItem`
