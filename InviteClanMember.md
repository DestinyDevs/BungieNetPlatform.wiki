## Info
Send a member an invitation to join the clan.
* **URI:** [[/Group/{groupId}/InviteToClan/{membershipId}/{clanMembershipType}/|https://www.bungie.net/Platform/Group/{groupId}/InviteToClan/{membershipId}/{clanMembershipType}/]]
* **Method:** POST
* **Accessibility:** Private
* **Service:** [[GroupService|Endpoints#GroupService]]

## Parameters
### Path Parameters
Name | Description
---- | -----------
groupId | 
membershipId | 
clanMembershipType | 

### Query String Parameters
None

### JSON POST Parameters
Name | Description
---- | -----------
title | 
message | 

## Example
POST https://www.bungie.net/Platform/Group/177526/InviteToClan/5197148/2/
```javascript
{
    "title": "",
    "message": "Join our clan bro!"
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
