```js

{
  entities: {
    playlists: {
      1: {
        id: 33,
        body: "Songs that help me study",
        authorId: 6,
      },
      2: {
        id: 17,
        body: "Ready for the gym",
        authorId: 38,
      },
      3: {
        id: 45,
        body: "Songs for my morning commute",
        authorId: 23,
      }
    },
    users: {
      11: {
        id: 26,
        username: "musicLover123",       
      },
      25: {
        id: 25,
        username: "manny_litt"
      }
    },
    likes: {
        1: {
           id: 6, 
           userId: 7,
           playlistId: 9
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    playlistForm: ["Playlist description cannot be blank"],
  },
  session: { currentUserId: 30 }
}

```