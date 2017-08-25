<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Example
```javascript
{
    // Type: [#/components/schemas/Community.CommunityLiveStatus]
    "Response": {
        // Type: string:date-time
        "dateStatusUpdated": "",
        // Type: string
        "url": "",
        // Type: string
        "partnershipIdentifier": "",
        // Type: [#/components/schemas/Partnerships.PartnershipType]
        "partnershipType": 0,
        // Type: string
        "thumbnail": "",
        // Type: string
        "thumbnailSmall": "",
        // Type: string
        "thumbnailLarge": "",
        // Type: integer:int64
        "destinyCharacterId": 0,
        // Type: [#/components/schemas/User.UserInfoCard]
        "userInfo": {
            // Type: string
            "supplementalDisplayName": "",
            // Type: string
            "iconPath": "",
            // Type: [#/components/schemas/BungieMembershipType]
            "membershipType": 0,
            // Type: integer:int64
            "membershipId": 0,
            // Type: string
            "displayName": ""
        },
        // Type: integer:uint32
        "currentActivityHash": 0,
        // Type: string:date-time
        "dateLastPlayed": "",
        // Type: string:date-time
        "dateStreamStarted": "",
        // Type: string
        "locale": "",
        // Type: integer:int32
        "currentViewers": 0,
        // Type: integer:int32
        "followers": 0,
        // Type: integer:int32
        "overallViewers": 0,
        // Type: boolean
        "isFeatured": false,
        // Type: string
        "title": "",
        // Type: integer:uint32
        "activityModeHash": 0,
        // Type: string:date-time:nullable
        "dateFeatured": "",
        // Type: number:float
        "trendingValue": 0,
        // Type: boolean
        "isSubscribable": false
    },
    // Type: [#/components/schemas/Exceptions.PlatformErrorCodes]
    "ErrorCode": 0,
    // Type: integer:int32
    "ThrottleSeconds": 0,
    // Type: string
    "ErrorStatus": "",
    // Type: string
    "Message": "",
    // Type: Dictionary<string,string>
    "MessageData": {},
    // Type: object
}

```

## References
1. https://bungie-net.github.io/multi/schema_Community-CommunityLiveStatus.html#schema_Community-CommunityLiveStatus
