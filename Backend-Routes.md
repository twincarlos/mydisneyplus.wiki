## Sessions
`GET /api/auth/`
* Returns information for the logged in user.

`POST /api/auth/signup`
* Signs up a new user.

`POST /api/auth/login`
* Logs in an existing user.

`DELETE /api/auth`
* Logs out a logged-in user.

## Profiles
`GET /api/profiles`
* Returns all the profiles associated with the logged-in user.

`POST /api/profiles`
* Creates a new user profile.

`GET /api/profiles/profile_id`
* Returns information about one specific user profile.

`PUT /api/profiles/profile_id`
* Updates an existing user profile.

`DELETE /api/profiles/profile_id`
* Deletes an existing user profile.

`GET /api/profiles/profile_id/favorite/content_id`
* Favorites a movie or show.

`GET /api/profiles/profile_id/unfavorite/content_id`
* Removes a movie or show from user profile's favorites.

## Contents
`GET /api/contents`
* Returns every content available to a logged-in user.

`POST /api/contents`
* Creates a new movie or show.

`GET /api/contents/content_id`
* Returns information about one specific movie or show.

`PUT /api/contents/content_id`
* Updates information about an existing movie or show.

`DELETE /api/contents/content_id`
* Deletes an existing movie or show.