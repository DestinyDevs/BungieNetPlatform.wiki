<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **URI:** [[/App/GetAccessTokensFromCode/|https://www.bungie.net/Platform/App/GetAccessTokensFromCode/]]
* **Method:** POST
* **Accessibility:** Public
* **Service:** [[ApplicationService|Endpoints#ApplicationService]]

## Parameters
### Path Parameters
None

### Query String Parameters
None

### JSON POST Parameters
None

## Example
### Request
```javascript
POST https://www.bungie.net/Platform/App/GetAccessTokensFromCode/
X-API-Key: {your-api-key}
{"code":"{your-authorization-code}"}
```

### Response
```javascript
{
    "Response": {
        "accessToken": {
            "value": "CI0BEuYBACCK+c0ibGQRszz5+ReUOIYyuX9LRME2jyplF/ze3pwm8cAAAABcvEKwN5Ic5mRsWRsEdPPlWLLzu+TRk/CDJxcIspqt+MaJdnzn+wOrGMoq/26PJwI1fLXvyqhxaIu1bBCYpMM3Em5jKtNZsfNi7wN0if6kuAvz6vR48rD4RfATCAHh9dkYgBQzq/zIia7wVLosy3uig5P+AKgBNOz9BVmOZWMoWO7pA1rZyEdHxhUXLoVDYESDYCjYKk+8QuAT6Fcz6leUjChKnD3FF2JgKg8dhT3kSyprkFjTefj59vNPWWR0rlA=",
            "readyin": 0,
            "expires": 3600
        },
        "refreshToken": {
            "value": "CI0BEoYCACC3qVg8tDt+bS9l2sGyXCFszhiHPTbwb0l6Bl6b25VCU+AAAAAgVg0o/IarWkrO+NSqz03PUduEeEwVTU0GpG8HdSPm5m8AMcMNvaAHvbdiFeGatePvkUcy2xNF/uoIx5iZ9IAtjU+aduX5ABHLK+nn8GqTkbfYT03GsyMK6bHIMD+oxFkDpUOau7e9VgdWRTrBrT6urNpdL07UQN/RmJBx5aBMFZ1NRW3BlLAMtZ9QrgBfKIv4vi0eXgpL8ap8HrQTUtiqVhBXE9KeQ5pFjUUZPXb1cUfogoC6+W0QNiwHZaZsmB1jjxaWvVEiEM0dDYkmFsCnpFFyFJZnWbMRT+YmYH8L3w==",
            "readyin": 1800,
            "expires": 7776000
        },
        "scope": 225
    },
    "ErrorCode": 1,
    "ThrottleSeconds": 0,
    "ErrorStatus": "Success",
    "Message": "Ok",
    "MessageData": {}
}
```

## References
https://www.bungie.net/en/Help/Article/45481