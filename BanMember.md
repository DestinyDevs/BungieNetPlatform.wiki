## Info
Ban a member for a period of time from a group that the current user is an admin for. 
* **URI:** [[/Group/{groupId}/Members/{membershipId}/Ban/|https://www.bungie.net/Platform/Group/{groupId}/Members/{membershipId}/Ban/]]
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
comment | 
length | 

## Example
POST https://www.bungie.net/Group/39966/Members/5197148/Ban/
```javascript
{
    "comment": "You were banned for a week for being too hipster.",
    "length": 1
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
1. https://www.bungie.net/Scripts/bungienet/clans/clans.min.js
