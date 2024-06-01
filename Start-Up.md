At startup the following calls are made:

* (GET) URL: https://graph.microsoft.com/v1.0/me
  * {'params': {}, 'headers': {}, 'allow_redirects': True, 'verify': True}
* If necessary the access token is then [[refreshed|Authentication-Token-Management]], and then /me is retrieved again
