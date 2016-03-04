## Info
Create a new group. 
* **URI:** [[/Group/Create/V2/|https://www.bungie.net/Platform/Group/Create/V2/]]
* **Method:** POST
* **Accessibility:** Private
* **Service:** [[GroupService|Endpoints#GroupService]]

## Parameters
### Path Parameters
None

### Query String Parameters
None

### JSON POST Parameters
Name | Description
---- | -----------
name | 
clanCallSign | 
motto | 
about | 
theme | 
tags | 
avatarImageIndex | 
isPublic | 
membershipOption | 
isPublicTopicAdminOnly | 
isDefaultPostPublic | 
clanMembershipTypes | 
attributes | 
allowChat | 
locale | 
clanReviewType | 
clanName | 

## Example
POST https://www.bungie.net/Platform/Group/Create/V2/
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
