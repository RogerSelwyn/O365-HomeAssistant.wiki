# Start up

The following calls are made:
* (GET) URL: https://graph.microsoft.com/v1.0/me/calendars?%24top=50
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get list of calendars_
* (GET) URL: https://graph.microsoft.com/v1.0/me/calendars/{obscure_guid} 
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get the base calendar to setup for future calls_

# Every 30 seconds for each calendar:
* (GET) URL: https://graph.microsoft.com/v1.0/me/calendars/{obscure_guid}/calendarView
  * {'params': {'$top': 999, 'startDateTime': '2024-06-01T00:00:00.000000+00:00', 'endDateTime': '2024-06-03T10:11:52.003040+00:00', '$select': 'categories,seriesMasterId,showAs,attendees,reminderMinutesBeforeStart,start,body,end,location,isAllDay,subject,isReminderOn,sensitivity'}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get required events within offsets including todays events for HA core - (0-48) - for `data` attribute_

# HA Core Calendar or other GUI card refresh:
* (GET) URL: https://graph.microsoft.com/v1.0/me/calendars/{obscure_guid}/calendarView
  * {'params': {'$top': 999, 'startDateTime': '2025-01-27T00:00:00+00:00', 'endDateTime': '2025-03-10T00:00:00+00:00', '$select': 'categories,seriesMasterId,showAs,attendees,reminderMinutesBeforeStart,start,body,end,location,isAllDay,subject,isReminderOn,sensitivity'}, 'headers': {}, 'allow_redirects': True}
  * _Calendar pane requests data from a few days before start of month to a few days after end of month_