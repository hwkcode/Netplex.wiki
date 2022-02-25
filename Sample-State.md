# Sample State

```javascript
{
    entities: {
        users: {
            38: {
                id: 38,
                email: davidrose7283@gmail.com,
                profileIds: [1, 2]
            }
        },
        profiles: {
            1: {
                id: 1,
                name: alexis,
                userId: 38,
                languageId: 1,
                maturityRatingId: 7
            },
            2: {
                id: 2,
                name: moira,
                userId: 38,
                languageId: 1,
                maturityRatingId: 7
            },
            3: {
                id: 3,
                name: moonrocket,
                userId: 3,
                languageId: 2,
                maturityRatingId: 4
            }
        },
        movies: {
            52: {
                id: 52,
                title: "Despicable Me 2",
                year: 2013,
                description: "More gadgets, more minions, more mayhem! As Gru turns his back on his baddie ways to care for his girls, a secret agency 
                              recruits him to fight evil.",
                runtime: 97,
                actorIds: [5, 15, 67, 84, 101, 167, 199, 213, 345, 355, 397],
                genreIds: [2, 8, 12],
                maturityRatingId: 2,
                keywords: [2, 8, 14],
                writerIds: [67, 87],
                directorIds: [19, 127]
            }
        },
        tvShows: {
            17: {
                id: 17,
                title: "Schitt's Creek",
                year: 2015,
                description: "Suddenly broke, the formerly filthy-rich Rose family is reduced to living in a ramshackle motel in a town they once bought 
                              as a joke: Schitt's Creek.",
                season: 6,
                actorIds: [3, 7, 11, 26, 53, 75, 85, 121, 197, 205, 287, 315],
                genreIds: [3, 5, 7],
                maturityRatingId: 7,
                keywords: [15, 89],
                creatorIds: [56, 58],
            }
        },
        episodes: {
            3: {
                id: 3,
                title: "Happy Ending",
                description: "Rain! Cancellations! Untoward issues with the masseuse! David and Patrick's wedding day arrives - and with it, drama.",
                runtime: 24,
                tvShowId: 17,
                season: 6
            }
        },
        genres: {
            5: {
                id: 3,
                name: "TV Comedies"
            },
            7: {
                id: 3,
                name: "Sitcoms"
            }
        },
        actors: {
            75: {
                id: 75,
                name: "Eugene Levy",
            },
            345: {
                id: 345,
                name: "Steve Carell",
            }
        },
        creators: {
            56: {
                id: 56,
                name: "Daniel Levy",
            },
            58: {
                id: 58,
                name: "Eugene Levy",
            }
        },
        directors: {
            19: {
                id: 19,
                name: "Pierre Coffin",
            },
            127: {
                id: 127,
                name: "Chris Renaud",
            }
        },
        writers: {
            67: {
                id: 67,
                name: "Cinco Paul",
            },
            87: {
                id: 87,
                name: "Ken Daurio",
            }
        },
        maturityRatings: {
            2: {
                id: 2,
                maturityRating: "PG"
            },
            7: {
                id: 7,
                maturityRating: "TV-MA"
            }
        },
        languages: {
            1: {
                id: 1,
                language: "English",
            },
            2: {
                id: 2,
                language: "Chinese",
            }
        },
        keywords: {
            15: {
                id: 15,
                keyword: "irreverent",
            },
            89: {
                id: 89,
                keyword: "witty",
            }
        },
        myLists: {
            3: {
                id: 3,
                movieIds: [52, 247, 523],
                tvShowIds: [17, 35, 87],
                userId: 38
            }
        },
    session: {
        currentUserId: 38,
        currentProfileId: 1
    },
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"]
    }
}