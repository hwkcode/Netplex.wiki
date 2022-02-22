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
    - ProfileIndex 
        - ProfileIndexItem<br>
<br>
    - NavBar<br>
    - FeatureVideo
    - VideoIndex
        - VideoIndexRow
            - VideoIndexItem
    - Footer
 
- `/browse/my-list`

- `/profiles/manage`
    - ProfileForm

- `/YourAccount`

## Modals:
- signup
- settings
- post
- reply
- profileDetails