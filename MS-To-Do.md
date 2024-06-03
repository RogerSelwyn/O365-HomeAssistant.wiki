# Start up

The following calls are made:
* (GET) URL: https://graph.microsoft.com/v1.0/me/todo/lists
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get list of calendars_
* (GET) URL: https://graph.microsoft.com/v1.0/me/todo/lists/{obscure_guid}
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get the base to do list to setup for future calls_

# Every 30 seconds:
* (GET) URL: https://graph.microsoft.com/v1.0/me/todo/lists/{obscure_guid}
  * {'params': {'$top': 100, '$filter': "duedatetime/dateTime ge '2024-06-02T07:43:39' and duedatetime/dateTime le '2024-06-04T07:43:39'"}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get required To Dos, use our time offsets if required - -24 --> 24 for array attributes_