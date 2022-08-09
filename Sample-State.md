``` {
    entities: {
      songs: { 
        1: {
            id: 1,
            title: "Mare",
            albumId: 1,
            artistId: [1, 2]
        },
        2: {
            id: 2,
            title: "Close to Me",
            albumId: 1,
            artistId: [1, 3, 4]
        },
        3: {
            id: 3,
            title: "Time Flies",
            albumId: 4,
            artistId: [2, 5]
        },
        4: {
            id: 4,
            title: "U Move, I Move (feat. Jhene Aiko)",
            albumId: 2,
            artistId: [6, 7]
        },
        5: {
            id: 5,
            title: "Don't Walk Away (feat. Koffee)",
            albumId: 2,
            artistId: [7, 9]
        },
        6: {
            id: 6,
            title: "Essence (feat. Tems)",
            albumId: 3,
            artistId: [4, 8]
        },
      },
      albums: {
        1: {
          id: 1,
          name: "Sounds of My World",       
        },
        2: {
          id: 2,
          name: "Bigger Love",       
        },
        3: {
          id: 3,
          name: "Made in Lagos",       
        },
        4: {
          id: 4,
          name: "Twice As Tall",       
        },
      },
      artists: {
        1: {
          id: 1,
          artist: "Juls",       
        },
        2: {
            id: 2,
            artist: "Sauti Sol",       
          },
        3: {
            id: 3,
            artist: "JAEL",       
        },
        4: {
            id: 4,
            artist: "WizKid",       
        },
        5: {
            id: 5,
            artist: "Burna Boy",       
        },
        6: {
            id: 6,
            artist: "Jhene Aiko",       
        },
        7: {
            id: 7,
            artist: "John Legend",       
        },
        8: {
            id: 8,
            artist: "Tems",       
        },
        9: {
            id: 9,
            artist: "Koffee",       
        }
      },
      playlists: {
          1: {
            id: 1,
            title: "A love that flows, grows",
            userId: 1,
            songIds: [2, 4, 5]
          },
          2: {
            id: 1,
            title: "Pianists",
            userId: 2,
            songIds: [4, 5]
          }
        },
      queue: {
          1: { songId: 1 },
          2: { songId: 5 },
          3: { songId: 3 }
        },
      likedSongs: {
          1: { songId: 4 },
          2: { songId: 7 },
          3: { songId: 3 }
        }
    },
    users: {
        1: {
          id: 1,
          username: "miss_keyz",
          avatar: "urlimg1.jpg"   
        },
        2: {
          id: 2,
          username: "RiniFilipini",
          avatar: "urlimg2.jpg"
        }
      },
    ui: {
      loading: true/false,
    },
    errors: {
      login: ["Please enter correct log-in information."],
      search: ["Sorry, no results found."]
    },
    session: { currentUserId: 1 }
  }
```