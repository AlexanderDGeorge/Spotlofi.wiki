~~~

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Alex"
      },
      2: {
        id: 2,
        username: "Eric"
      },
      3: {
        id: 3,
        username: "Ryan"
      },
      4: {
        id: 4,
        username: "Lil Uzi"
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
        user_id: 4,
        name: "New Patek",
        song_url: "song-url.com"
      }
    }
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