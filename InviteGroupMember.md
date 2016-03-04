## Info
Send a user an invitation to join the group.
* **URI:** [[/Group/{groupId}/Invite/{membershipId}/|https://www.bungie.net/Platform/Group/{groupId}/Invite/{membershipId}/]]
* **Method:** POST
* **Accessibility:** Private
* **Service:** [[GroupService|Endpoints#GroupService]]

## Parameters
### Path Parameters
Name | Description
---- | -----------
groupId | 
membershipId | 

### Query String Parameters
None

### JSON POST Parameters
Name | Description
---- | -----------
title | 
message | 

## Example
POST https://www.bungie.net/Platform/Group/177526/InviteGroupMember/5197148/
```javascript
{
    "title": "",
    "message": "Join our group bro!"
}
```
 ```javascript
{
    "Response": 0,
    "ErrorCode": 1,
    "ThrottleSeconds": 0,
    "ErrorStatus": "Success",
    "Message": "Ok",
    "MessageData": {}
}
```

## References
