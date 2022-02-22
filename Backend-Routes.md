# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up user
* `GET /api/users/:user_id` - show user information
* `DELETE /api/users/:user_id` - delete user account

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `profiles`
* `GET /api/profiles` - show user's profiles
* `POST /api/profiles` - create profile
* `GET /api/profiles/:profile_id` - show specific profile
* `PATCH /api/profiles/:profile_id` - edit profile
* `DELETE /api/profiles/:profile_id` - delete profile 

### `videos`
* `GET /api/videos` - show relevant videos
* `GET /api/videos/:video_id` - show selected video 

### `my_lists`
* `GET /api/my_lists/:user_id` - show user's My List videos
* `POST /api/my_lists/:user_id` - add video to user's My List
* `DELETE /api/my_lists/:user_id` - delete video from user's My List

### `genres`
* `GET /api/genres/` - show array of genres
* `GET /api/genres/:id` - show videos for specified genre