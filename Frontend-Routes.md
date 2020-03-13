## Component Organization
* Root
  * App
    * Nav (Home, Search, Liked Songs, Playlists)
    * Content (Displays selected element of NavBar)
    * Player (Displays music player)

## App Routes
### Session
* `/`
  * `SignIn`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/recommended`
  * `RecommendedIndex`
    * `RecommendedIndexItem`
### User
* `/users/:userID`
  * `ProfileComponent`
  * `SongIndex` - user library
    * `SongIndexItem`
  * `PlaylistIndex` - user playlists
### Playlists
* `/playlists`
  * `PlaylistShow`
* `/playlists/new`
  * `PlaylistForm`
* `/playlists/:playlistID`
  * `PlaylistShow`
  * `SongIndex`
    * `SongIndexItem`