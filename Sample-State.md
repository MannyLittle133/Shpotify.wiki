```js

{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Chief Keef",
        age: 300
      }
    },
    playlists: {
      1: {
        id: 1,
        name: "My Playlist",
        songIds: [1, 2, 3]
      }
    },
    songs: {
      1: {
        id: 1,
        name: "Sosa",
        artistId: 1
      }
    },
    albums: {
      1: {
        id: 1,
        name: "Finally Rich",
        songIds: [1, 2, 3]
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
}

```