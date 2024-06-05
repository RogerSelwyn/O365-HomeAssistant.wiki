# Start up

The following calls are made:
* (GET) URL: https://graph.microsoft.com/v1.0/me/todo/lists
  * {'params': None, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get list of calendars_
* (GET) URL: https://graph.microsoft.com/v1.0/me/mailFolders
  * {'params': {'$filter': "displayName eq 'Test'", '$top': 1}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get first level folder `Test`_
* (GET) URL: https://graph.microsoft.com/v1.0/me/mailFolders/{obscure_guid}
  *  {'params': {'$filter': "displayName eq 'homeassistant'", '$top': 1}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get second level folder `homeassistant`_

# Every 30 seconds:
* (GET) URL: https://graph.microsoft.com/v1.0/me/mailFolders/{obscure_guid}
  * {'params': {'$top': 5, '$orderby': 'receivedDateTime desc', '$select': 'flag,hasAttachments,from,toRecipients,receivedDateTime,attachments,subject,isRead,sender,ccRecipients,importance'}, 'headers': {}, 'allow_redirects': True, 'verify': True}
  * _Get required mails_