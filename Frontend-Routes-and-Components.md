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
    - `NavBar`
    - `FeatureVideo`
    - `VideoIndex`
        - `VideoIndexRow`
            - `VideoIndexItem`
    - `Footer`<br>

    - <em>Note: The following redirect to `/browse` with Select/Manage Profiles modal</em>
        - `/profile` 
        - `/profiles`
        - `/home` 
--------
- `/browse/my-list`
    - `NavBar`
    - `VideoIndexRow`
        - `VideoIndexItem`
    - `Footer`
--------
- `/profiles/manage`
    - `ProfileForm`
--------
- `/YourAccount`
    - `MembershipAndBilling`
    - `PlanDetails`
    - `Settings`
    - `ProfileAndParentalControls`
--------
- `/latest`
    - `NavBar`
    - `VideoIndex`
        - `VideoIndexRow`
            - `VideoIndexItem`
    - `Footer`
--------
- `/search?q={query_string}`
    - `NavBar`
    - `VideoIndexRow`
        - `VideoIndexItem`
    - `Footer`
--------
- `/browse/genre/83` 
    - `NavBar`
    - `Genres` 
    - `FeatureVideo`
    - `TVShowIndex`
    - `Footer`
--------
- `/browse/genre/:genreId?bc=83`
    - `NavBar`
    - `FeatureVideo`
    - `TvShowIndex`
        - `TVShowIndexRow`
            - `TVShowIndexItem`
    - `Footer`
--------
- `browse/genre/34399`
    - `NavBar`
    - `Genres` 
    - `FeatureVideo`
    - `MovieIndex`
    - `Footer`
--------
- `/browse/genre/:genreId?bc=34399`
    - `NavBar`
    - `FeatureVideo`
    - `MovieIndex`
        - `MovieIndexRow`
            - `MovieIndexItem`
    - `Footer`
--------
- `/watch/:TvShowId`
    - `videoPlayer`
--------
- `/watch/:MovieId`
    - `videoPlayer`
--------
- `/NotFound`
    - `ErrorPage`

## Modals:
- Select/Manage Profiles