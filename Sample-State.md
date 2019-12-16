~~~

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Alex"
        playlist_ids: [0, 1]
      },
      2: {
        id: 2,
        username: "Eric"
        playlists_ids: [25]
      },
      3: {
        id: 3,
        username: "Ryan"
        playlists_ids: [1, 3]
      }
    },
    playlists: {
      1: {
        id: 1,
        user_id: 1,
        title: "myPlaylist",
        description: ""
      },
      2: {
        id: 2,
        user_id: 1,
        title: "Road Jams",
        description: "songs for the road"
      },
      22: {
        id: 22,
        user_id: 2,
        title: "Wack Music",
        description: "I have terrible taste in music"
      }
    },
    songs: {
      46752: {
        id: 46752,
        playlist_id: 1,
        artist_id: 4,
        name: "New Patek",
        song_url: "song-url.com"
      }
    },
    artists: {
      0: {
         id: 0,
         name: "Lil Uzi"
      }
    },
    albums: {
      0: {
         id: 0,
         artist_id: 0,
         name: "Luv is Rage"
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 1 }
}

~~~