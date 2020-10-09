```js
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Over the Rainbow",
        artistId: 11,
        genre: 'Classics',
        description: 'Always a hit',
        songURL: ,
        albumCoverURL: ,
      },
      2: {
        id: 2,
        title: "Blue Skies",
        artistId: 25,
        genre: 'New EDM',
        description: 'Feel good electro jazz',
        songURL: ,
        albumCoverURL: ,
      },
      3: {
        id: 3,
        title: "Walking on Sunshine",
        artistId: 11,
        genre: '2000s Pop',
        description: 'Disney channel classic',
        songURL: ,
        albumCoverURL: ,
      }
    },
    users: {
      11: {
        id: 11,
        username: 'HappyGoLucky',
        email: "whothis@gmail.com",
        profileImageURL: ,
      },
      25: {
        id: 25,
        username: 'DJBloo',
        email: "guestuser@yahoo.com",
        profileImageURL: ,
      }
    },
    comments: {
      123: {
        id: 123,
        body: "bringing sunshine to my morning", 
        songId: 3,
        authorId: 25
      },
      246: {
        id: 246,
        body: "did we find unicorns?",
        songId: 1,
        authorId: 11
      }
    },
  },
  ui: {
    modal: true/false,
    currentSongId: 3,
  },
  errors: {
    login: ["Incorrect email/password combination"],
    songForm: ["Song title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```