# React Component Hierarchy with Wireframes

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar
+ `NavBar`
  + Components:
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`

**Note:** All other components are rendered inside of `MainPage`

## ImageFeed
+ `ImageFeedContainer` + `ImageIndex`
  + Route: `/#`
  + State: `images`, `users`
  + Components:
      + `ImageIndexItem`
        + State: `images[:id]`, `users[:id]`

**everything in italics below needs to be refactored**

_+ `ProfileIndexContainer` + `ImageIndex`_
  _+ Route: `/#/users/:userId`_
  _+ State: `images`, `users`_
  _+ Components:_
    _+ `ImageIndexItem`_
      _+ State: `images[:id]`, `users[:id]`_

_+ `ImageShowContainer` + `ChirpShow`_
  _+ Route: `/#/chirps/:chirpId`_
  _+ State: `chirps[:id]`, `users[:id]`_

_+ `ImageFormContainer` + `ChirpForm`_
  _+ Route: `/#/chirps/new` and `/#/chirps/:chirpId/edit`_
  _+ State:`errors.chirpForm`_

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`

## UsersSearch
+ `UserSearchIndexContainer` + `UserSearchIndex`
  + Route: `/#/`
  + State: `ui`
  + Components:
    + `UserSearchIndexItem`
    + State: none (will be made with separate ajax)