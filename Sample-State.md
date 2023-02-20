    {
    entities: {
        users: {
            1: {
                id: 1,
                username: "Kinkatse",
                channelColor: "Green",
                profilePicURL: "...",
                bannerPicURL: "...",
                videoIds: [1, 3, 6],
                subscriptionsIds: [2, 4, 7],
                playlistIds: [1, 5, 8]
            },
            2: {
                id: 2,
                username: "Carly",
                channelColor: "Pink",
                profilePicURL: "...",
                bannerPicURL: "...",
                videoIds: [2, 4, 5],
                subscriptionsIds: [1, 3],
                playlistIds: [2, 7]
            }
        },
        videos: {
	    1: {
                id: 1,
                title: "first video",
                description: "the first ever video",
                views: 20,
                category: "informative",
                tags: ["funny", "cool"],
                created_at: 'Thur Jul 1 2021 at 12:00 PM',
                videoURL: "...",
                thumbnailPicURL: "...",
                uploaderId: 1,
                commentIds: [1, 2, 5, 8],
                likeIds: [3, 7, 9]
            },
            2: {
                id: 2,
                title: "how to be ninja",
                description: "nigahiga copy",
                views: 1,000,000,
                category: "how-to",
                tags: ["funny", "best"],
                created_at: 'Mon Feb 20 2023 at 12:00 PM',
                videoURL: "...",
                thumbnailPicURL: "...",
                uploaderId: 1,
                commentIds: [3, 4, 6],
                likeIds: [1, 2, 5]
            },
            3: {
                id: 3,
                title: "Hong Kong vlog",
                description: "visiting Hong Kong",
                views: 5,
                category: "vlog",
                tags: ["exciting", "hong kong"],
                created_at: 'Wed Sept 7 2022 at 12:00 PM',
                videoURL: "...",
                thumbnailPicURL: "...",
                uploaderId: 2,
                commentIds: [7, 9],
                likeIds: [4, 6]
            }
        },
        comments: {
            1: {
                id: 1,
                body: "funny video",
                created_at: 'Thur Jul 1 2021 at 6:00 PM',
                commenterId: 2,
                videoId: 1,
                likeIds: [11, 12, 13],
                replyId: null
            },
            2: {
                id: 2,
                body: "thank you!",
                created_at: 'Fri Jul 2 2021 at 5:00 PM',
                commenterId: 1,
                videoId: 1,
                likeIds: [],
                replyId: 1
            },
            3: {
                id: 3,
                body: "first!",
                created_at: 'Wed Jun 30 2021 at 11:30 AM',
                commenterId: 2,
                videoId: 1,
                likeIds: [15, 16],
                replyId: null
            }
        },
        likes: {
            1: {
                id: 1,
                likerId: 2,
                likeableType: "video",
                likeableId: 2
            },
            15: {
                id: 15,
                likerId: 1,
                likeableType: "comment",
                likeableId: 3
            }
        },
        playlists: {
            1: {
                id: 1,
                name: "history",
                created_at: 'Wed Jun 30 2021 at 11:30 AM',
                userId: 1,
                videoIds: [1, 3, 5]
            },
            2: {
                id: 2,
                name: "liked videos",
                created_at: 'Wed Jun 30 2021 at 11:30 AM',
                userId: 1,
                videoIds: [2]
            },
            3: {
                id: 3,
                name: "places to visit",
                created_at: 'Wed Jun 30 2021 at 11:30 AM',
                userId: 1,
                videoIds: [3]
            }
        },
    },
    ui: {
        videoPlayer: {
            play: true,
            playTime: '3:56',
            playbackSpeed: 2,
            maxScreen: true,
            quality: 1080,
            videoId: 2,
            nextVideoId: 3,
            prevVideoId: 1
        },
        miniVideoPlayer: {
            play: true,
            playTime: '1:32',
            playbackSpeed: 1,
            maxScreen: false,
            quality: 720,
            videoId: 2,
            nextVideoId: 3,
            prevVideoId: 1
        },
        loading: true/false,
        modal: {
            type: "create video"
        }
    },
    errors: {
        login: ["Invalid username or password"]
    },
    session: {
        currentUserId: 1
    }
    }