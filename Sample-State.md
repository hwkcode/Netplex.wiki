# Sample State

```
{
    entities: {
        users: {
            26: {
                id: 26,
                email: davidrose7283@gmail.com,
                profileIds: [1, 2]
            }
        },
        profiles: {
            1: {
                id: 1,
                name: alexis,
                userId: 26,
                languageId: 1,
                maturityRatingId: 7
            },
            2: {
                id: 2,
                name: moira,
                userId: 26,
                languageId: 1,
                maturityRatingId: 7
            },
            3: {
                id: 3,
                name: moonrocket;
                userId: 12,
                languageId: 2,
                maturityRatingId: 4
            }
        },
        movies: {
            52: {
                id: 52,
                title: "Despicable Me 2",
                year: 2013,
                description: "More gadgets, more minions, more mayhem! As Gru turns his back on his baddie ways to care for his girls, a secret agency recruits him to fight evil.",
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
                description: "Suddenly broke, the formerly filthy-rich Rose family is reduced to living in a ramshackle motel in a town they once bought as a joke: Schitt's Creek.",
                season: 6,
                actorIds: [3, 7, 11, 26, 53, 85, 121, 197, 205, 287, 315],
                genreIds: [3, 5, 7],
                maturityRatingId: 7,
                keywords: [15, 44]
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
    session: {
        currentUserId: 26,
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