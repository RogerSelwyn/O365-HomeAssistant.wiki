# Chats
## Start up

The following calls are made:
* (GET) URL: https://graph.microsoft.com/v1.0/me/chats
  * {'params': {'$top': 20}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get last 20 chats_
* (GET) URL: https://graph.microsoft.com/v1.0//chats/{obscure_guid}/messages _(loop)_
  * {'params': {'$top': 10}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get messages for first chat_

If Update enabled - for each chat:
* (GET) URL: https://graph.microsoft.com/v1.0//chats/{obscure_guid}/members
  *  {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Find members of chat_

## Every 30 seconds:
* (GET) URL: https://graph.microsoft.com/v1.0/me/chats
  * {'params': {'$top': 20}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get last 20 chats_
* (GET) URL: https://graph.microsoft.com/v1.0//chats/{obscure_guid}/messages _(loop)_
  * {'params': {'$top': 10}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get messages for first chat_

If Update enabled - for each chat:
* (GET) URL: https://graph.microsoft.com/v1.0//chats/{obscure_guid}/members
  *  {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Find members of chat_

# Status (No `alternate_email`)
## Start up 

The following calls are made:
* (GET) URL: https://graph.microsoft.com/v1.0/me/presence
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get presence status_

* (GET) URL: https://graph.microsoft.com/v1.0/me/presence
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get presence status_

## Every 30 seconds:
* (GET) URL: https://graph.microsoft.com/v1.0/me/presence
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get presence status_

# Status (`alternate_email`)
## Start up 

The following calls are made:
* (GET) URL: https://graph.microsoft.com/v1.0/users/{alternate_email}
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get user by email_
* (GET) URL: https://graph.microsoft.com/v1.0/users/{obscure_guid}/presence
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get presence status_

## Every 30 seconds:
* (GET) URL: https://graph.microsoft.com/v1.0/users/{obscure_guid}/presence
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get presence status_