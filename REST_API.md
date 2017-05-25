REST API docs
***
## posting logs 
``` 
curl --data "group=(GROUP_NAME)&api=(API_KEY)&message=(message you want to log)" https:// api.snlogs.com/api/v1/logs
```
* (GROUP_NAME) ==> name of group you want to post logs to 
* (API_KEY) ==> api key for your apps
* (message) ==> message you want to display as logs

simple example: logging to app when new user signups 
```
curl --data "group=users&api=Xhjkjshdkjhkj&message=user: user1 just signup" https:// api.snlogs.com/api/v1/logs
```