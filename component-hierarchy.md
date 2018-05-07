## ****Functional Component Hierarchy****
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`
    * `TrackPlayerContainer` + `TrackPlayer`

## ****NavBar****
* `NavBar`
  * Components:
    * `SessionContainer` + `Session`
      * State: `session`, `users[session[:id]]`

## ****TrackPlayer****
* `TrackPlayerContainer` + `TrackPlayer`
  * State: `currentTrack`, `tracks[currentTrack[:id]]`

![alt text](https://github.com/Rmark92/Soundstorm/blob/master/wireframes/app.png?raw=true)

## ****Session****
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/log_in`, `/#/sign_up`
  * State: `errors.sessionForm`

![alt text](https://github.com/Rmark92/Soundstorm/blob/master/wireframes/session_form.png?raw=true)

## ****Tracks****
* `TrackIndexContainer` + `TrackIndex`
  * Route: `/#/`, `/#/users/:id`, `/#/users/:id/likes`, `/#/playlists/:id`
  * State: `tracks`, `users`
  * Components:
    * `TrackIndexItemContainer` + `TrackIndexItem`

* TrackIndexItemContainer + TrackIndexItem
  * Route: `/#/tracks`, `/#/users/:id`, `/#/users/:id/likes`, `/#/playlists/:id`
  * State: `tracks[:id]`, `currentTrack`

![alt text](https://github.com/Rmark92/Soundstorm/blob/master/wireframes/track_index.png?raw=true)

* `TrackShowContainer` + `TrackShow`
  * Route: `/#/tracks/:id`
  * State: `tracks[:id]`, `users[:id]`, `currentTrack`
  * Components:
    * `CommentFormContainer` + `CommentForm`
    * `CommentIndexContainer` + `CommentIndex`

* `TrackFormContainer` + `TrackForm`
  * Route: `/#/tracks/new`
  * State: `errors.trackForm`

![alt text](https://github.com/Rmark92/Soundstorm/blob/master/wireframes/track_form.png?raw=true)

## ****Comments****
* `CommentFormContainer` + `CommentForm`
  * Route: `/#/tracks/:id`
  * State: `errors.commentForm`

* `CommentsIndexContainer` + `CommentsIndex`
  * Route: `/#/tracks/:id`, `/#/users/:id/comments`
  * State: `comments`, `users`
  * Components:
    * `CommentIndexItem`

![alt text](https://github.com/Rmark92/Soundstorm/blob/master/wireframes/track_show.png?raw=true)

## ****Users****
* `UserShowContainer` + `UserShow`
  * Route: `/#/users/:id`
  * State: `users[:id]`, `tracks`
  * Components:
    * `TrackIndexContainer` + `TrackIndex`
    * `CommentIndexContainer` + `CommentIndex`
    * `PlaylistIndexContainer` + `PlaylistIndex`

![alt text](https://github.com/Rmark92/Soundstorm/blob/master/wireframes/user_show.png?raw=true)




