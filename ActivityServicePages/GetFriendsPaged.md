<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Returns a list of friends for a given membershipType.
* **URI:** [[/Activity/Friends/Paged/{membershipType}/{page}/|https://www.bungie.net/Platform/Activity/Friends/Paged/{membershipType}/{page}/]]
* **Method:** GET
* **Accessibility:** Private
* **Service:** [[ActivityService|Endpoints#ActivityService]]

## Parameters
### Path Parameters
Name | Description
---- | -----------
[[membershipType|Enums#BungieMembershipType]] | A valid Bungie.net membership type.
page | The current page to return.

### Query String Parameters
None

### JSON POST Parameters
None

## Example
https://www.bungie.net/Platform/Activity/Friends/Paged/2/1/
 Expired PSN token.
```javascript
{
    "ErrorCode": 1204,
    "ThrottleSeconds": 0,
    "ErrorStatus": "PSNExExpiredTicket",
    "Message": "Something went awry while trying to log you in.",
    "MessageData": {

    }
}
```
Expired Xbox Live token.
```javascript
{
    "ErrorCode": 1304,
    "ThrottleSeconds": 0,
    "ErrorStatus": "XblStsMissingToken",
    "Message": "We were unable to lookup your Gamertag or your Xbox Live Access Token is missing.  Please reauthenticate\/sign-out and sign back in. If you continue to see this message head over to help.bungie.net or the #bnetissues forum.",
    "MessageData": {

    }
}
```

## References
