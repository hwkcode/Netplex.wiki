# Frontend Routes and Components

## Organization for Frontend Components:
- Root
    - App
        - `NavBar` 
        - [ Main Component ]
        - `Footer`

## If not logged in:

- `/` 
    - `SplashContent`
        - `LoginHeader`
        - `JoinPrompt`
- `/login`
    - `Session Form`

----

Note: We cannot have a shared session form for signup/sign in as they are quite different from each other for Quacker.

## Either: 
- `/explore`
    - `SearchBar`
    - `PostsIndex`
        - `PostsIndexItem`
- `/users/:userId`
    - `ProfileBanner`
    - `UserInfo`
    - `ProfileTabs`
        - `PostsIndex`
            - `PostsIndexItem`
- `/chirps/:chirpId`
    - `ChirpDetails`
    - `RepliesIndex`
        - `ReplyIndexItem`
- `/replies/:replyId`
    - `ParentChirpDetails`
    - `ReplyDetails`
    - `RepliesIndex`
        - `ReplyIndexItem`
- `/search`
    - `SearchBar`
    - `ResultsTab`
        - `Top` (may be "Latest"/"People" instead, which will simply be indexes with index items)
            - `TopChirps`
                - `ChirpIndexItem`
            - `People`
                - `UserIndexItem`
            - `ChirpsIndex`
                - `ChirpIndexItem`
        

## If logged in:
- `/` (exact)
    - Redirects to `/home`
- `/home`
    - `ChirpForm`
    - `ChirpsIndex`
        - `ChirpIndexItem`


## Modals:
- signup
- settings
- post
- reply
- profileDetails