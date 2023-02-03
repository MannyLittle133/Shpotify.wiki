## HTML

- `GET` / - StaticPagesController#root

## API Endpoints

# users

- `GET` /users/:id to show a user's profile
- `PATCH` /users/:id to update a user's profile

# session

- `GET` /api/session - restore session
- `POST` /api/session - log in
- `DELETE` /api/session - log out

# playlists

- `GET` /playlists - to retrieve a list of playlists
- `GET` /playlists/:id - to retrieve a specific playlist
- `POST` /playlists - to create a new playlist
- `PATCH` /playlists/:id - to update a playlist
- `DELETE` /playlists/:id to - delete a playlist
- `POST` /playlists/:playlist_id/likes - to create a like for a playlist
- `DELETE` /playlists/:playlist_id/likes/:id - to delete a like for a playlist


# likes

- `POST` /playlists/:playlist_id/likes - to create a like for a playlist
- `DELETE` /playlists/:playlist_id/likes/:id - to delete a like for a playlist