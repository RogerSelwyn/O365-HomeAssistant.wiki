# Start up

The following calls are made:
* (GET) URL: https://graph.microsoft.com/v1.0/me/calendars
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get list of calendars_
* (GET) URL: https://graph.microsoft.com/v1.0/me/calendars/{obscure_guid} 
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get the base calendar to setup for future calls_

# Every 30 seconds:
* (GET) URL: https://graph.microsoft.com/v1.0/me/calendars/{obscure_guid}
  * {'params': {'$top': 999, 'startDateTime': '2024-05-31T23:00:00+00:00', 'endDateTime': '2024-06-01T23:00:00+00:00', '$select': 'seriesMasterId,location,showAs,end,categories,attendees,start,sensitivity,body,isAllDay,subject'}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get Today for HA core_
* (GET) URL: https://graph.microsoft.com/v1.0/me/calendars/{obscure_guid}
  * {'params': {'$top': 999, 'startDateTime': '2024-06-01T10:11:52.003033+00:00', 'endDateTime': '2024-06-03T10:11:52.003040+00:00', '$select': 'seriesMasterId,location,showAs,end,categories,attendees,start,sensitivity,body,isAllDay,subject'}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get required events within offsets - 0 --> 48 - for `data` attribute_