## Info
Changes the group membership type for a user. 
* **URI:** [[/Group/{groupId}/Members/{membershipId}/SetMembershipType/{membershipType}/|https://www.bungie.net/Platform/Group/{groupId}/Members/{membershipId}/SetMembershipType/{membershipType}/]]
* **Method:** POST
* **Accessibility:** Private
* **Service:** [[GroupService|Endpoints#GroupService]]

## Parameters
### Path Parameters
Name | Description
---- | -----------
groupId | 
membershipId | 
membershipType | 

### Query String Parameters
Name | Description
---- | -----------
clanPlatformType | 

### JSON POST Parameters
None

## Example
POST https://www.bungie.net/Platform/Group/177526/Members/6294617/SetMembershipType/0/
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
