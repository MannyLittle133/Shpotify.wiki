- /
1. Splash
- /login
1. SessionForm
- /signup
1. SessionForm
- /users/:userId
- /playlist/new
- /playlist/:playlistId
- /playlist/:playlistId/edit
- /artists
- /songs

      <Route exact path="/" component={Home} />
      <Route path="/login" component={Login} />
      <Route path="/library" component={Library} />
      <Route path="/search" component={Search} />
      <Route path="/albums/:albumId" component={Albums} />
      <Route path="/artists/:artistId" component={Artists} />
      <Route path="/playlists/:playlistId" component={Playlists} />
      <Route path="/profile" component={Profile} />
