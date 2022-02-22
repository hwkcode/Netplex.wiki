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
    - `NavBar
    - `FeatureVideo`
    - `VideoIndex`
        - `VideoIndexRow`
            - `VideoIndexItem`
    - `Footer`
 
- `/browse/my-list`

- `/profiles/manage`
    - `ProfileForm`

- `/YourAccount`
    - `MembershipAndBilling`
    - `PlanDetails`
    - `Settings`
    - `ProfileAndParentalControls`

- `/browse/genre/83` 
    - `NavBar`
    - `Genres` dropdown
    - `FeatureVideo`
    - `TVShowIndex`
    - `Footer`

- `/browse/genre/:genreId?bc=83`
    - `NavBar`
    - `FeatureVideo`
    - `TvShowIndex`
        - `TVShowIndexRow`
            - `TVShowIndexItem`
    - `Footer

- `browse/genre/34399`
    - `NavBar`
    - `Genres` dropdown
    - `FeatureVideo`
    - `MovieIndex`
    - `Footer`

- `/browse/genre/:genreId?bc=34399`
    - `NavBar`
    - `FeatureVideo`
    - `MovieIndex`
        - `MovieIndexRow`
            - `MovieIndexItem`
    - `Footer

- `/watch/:TvShowId`
    - `VideoControls`

- `/watch/:MovieId`
    - `VideoControls`

## Modals:
- signup
- settings
- post
- reply
- profileDetails