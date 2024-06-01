At startup the following calls are made:

* (GET) URL: https://graph.microsoft.com/v1.0/me
* If necessary the access token is then [[refreshed|Authentication-Token-Management]], and then /me is retrieved again
* (GET) URL: https://graph.microsoft.com/v1.0/me/calendars