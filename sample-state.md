```js
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Over the Rainbow",
        artistId: 11,
        genre: 'Classics',
        description: 'Always a hit'
      },
      2: {
        id: 2,
        title: "Blue Skies",
        artistId: 25,
        genre: 'New EDM',
        description: 'Feel good electro jazz'
      },
      3: {
        id: 3,
        title: "Walking on Sunshine",
        artistId: 11,
        genre: '2000's Pop',
        description: 'Disney channel classic'
      }
    },
    users: {
      11: {
        id: 11,
        username: 'HappyGoLucky',
        email: "whothis@gmail.com",      
      },
      25: {
        id: 25,
        username: 'DJBloo',
        email: "guestuser@yahoo.com",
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
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    songForm: ["Song title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```