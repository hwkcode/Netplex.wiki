# Frontend Routes and Components

## Organization for Frontend Components:
- Root
    - App
        - `NavBar` 
        - [ Main Component ]
        - `Footer`

## If not logged in:
- `/` 
    - `Splash`

- `/login`
    - `LoginForm`

- `/signup`
    - `SignupForm`

## If logged in:
- `/browse` 
    - `ProfileIndex`
        - `ProfileIndexItem`
    - `NavBar`
    - `FeatureVideo`
    - `VideoIndex`
        - `VideoIndexRow`
            - `VideoIndexItem`
    - `Footer`
 
- `/browse/my-list`
    - `NavBar`
    - `VideoIndexRow`
        - `VideoIndexItem`
    - `Footer`

- `/profiles/manage`
    - `ProfileForm`

- `/YourAccount`
    - `MembershipAndBilling`
    - `PlanDetails`
    - `Settings`
    - `ProfileAndParentalControls`

- `/latest`
    - `NavBar`
    - `VideoIndex`
        - `VideoIndexRow`
            - `VideoIndexItem`
    - `Footer`

- `/search?q={search_terms}`
    - `NavBar`
    - `VideoIndexRow`
        - `VideoIndexItem`
    - `Footer`

- `/browse/genre/83` 
    - `NavBar`
    - `Genres` 
    - `FeatureVideo`
    - `TVShowIndex`
    - `Footer`

- `/browse/genre/:genreId?bc=83`
    - `NavBar`
    - `FeatureVideo`
    - `TvShowIndex`
        - `TVShowIndexRow`
            - `TVShowIndexItem`
    - `Footer`

- `browse/genre/34399`
    - `NavBar`
    - `Genres` 
    - `FeatureVideo`
    - `MovieIndex`
    - `Footer`

- `/browse/genre/:genreId?bc=34399`
    - `NavBar`
    - `FeatureVideo`
    - `MovieIndex`
        - `MovieIndexRow`
            - `MovieIndexItem`
    - `Footer`

- `/watch/:TvShowId`
    - `videoPlayer`

- `/watch/:MovieId`
    - `videoPlayer`

## Modals:
- signup
- settings
- post
- reply
- profileDetails