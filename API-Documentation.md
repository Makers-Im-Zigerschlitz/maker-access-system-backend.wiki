This is the documentation of the backend API. It helps you to integrate third-party systems.

### `GET /auth`

_Get authentication status_

### `POST /auth/dologin`
_Authorize Users_

Parameters:
* username
* password

### `GET /auth/me`
_Get information about currently authorized user_


### `POST /auth/me/setpass`
_Set new password for currently logged in user_

Parameters:
* password