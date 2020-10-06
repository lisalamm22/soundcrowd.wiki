```js
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Over the Rainbow",
        artistId: 11,
      },
      2: {
        id: 2,
        title: "Blue Skies",
        artistId: 25,
      },
      3: {
        id: 3,
        title: "Walking on Sunshine",
        artistId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        email: "whothis@gmail.com",      
      },
      25: {
        id: 25,
        email: "guestuser@yahoo.com",
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    songForm: ["Song title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```