<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info
Get currently available vendors.  PREVIEW: This service is not yet active, but we are returning the planned schema of the endpoint for review, comment, and preparation for its eventual implementation.

* **URI:** [[/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/Vendors/|https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/Vendors/]]
* **Basepath:** https://bungie.net/Platform
* **Method:** GET
* **Service:** [[Destiny2|Endpoints#Destiny2]]
* **Permissions:** None
* **Officially Supported:** Yes

## Parameters
### Path Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
characterId | integer:int64 | Yes | The Destiny Character ID of the character for whom we're getting vendor info.
destinyMembershipId | integer:int64 | Yes | Destiny membership ID of another user. You may be denied.
membershipType | [[BungieMembershipType|BungieMembershipType]] | Yes | A valid non-BungieNet membership type.

### Query String Parameters
Name | Schema | Required | Description
---- | ------ | -------- | -----------
components | string | No | A comma separated list of components to return (as strings or numeric values).  See the DestinyComponentType enum for valid components to request.  You must request at least one component to receive results.

## Example
### Request
GET https://bungie.net/Platform/Destiny2/{membershipType}/Profile/{destinyMembershipId}/Character/{characterId}/Vendors/

### Response
Schema: [[List&lt;Destiny.Responses.DestinyVendorResponse&gt;|List-Destiny-Responses-DestinyVendorResponse-]]
PlatformErrorCode: 200
```javascript
{
    // Type: [[Destiny.Responses.DestinyVendorResponse|Destiny-Responses-DestinyVendorResponse]][]
    "Response": [
       // Type: [[Destiny.Responses.DestinyVendorResponse|Destiny-Responses-DestinyVendorResponse]]
        {
            // Type: [[SingleComponentResponse&lt;Destiny.Entities.Vendors.DestinyVendorComponent&gt;|SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorComponent-]]
            "vendor": {
                // Type: [[Destiny.Entities.Vendors.DestinyVendorComponent|Destiny-Entities-Vendors-DestinyVendorComponent]]
                "data": {
                    // Type: integer:uint32
                    "vendorHash": 0,
                    // Type: [[User.AckState|User-AckState]]
                    "ackState": {
                        // Type: boolean
                        "needsAck": false,
                        // Type: string
                        "ackId": ""
                    },
                    // Type: string:date-time
                    "nextRefreshDate": "",
                    // Type: boolean
                    "enabled": false,
                    // Type: boolean
                    "canPurchase": false,
                    // Type: [[Destiny.DestinyProgression|Destiny-DestinyProgression]]
                    "progression": {
                        // Type: integer:uint32
                        "progressionHash": 0,
                        // Type: integer:int32
                        "dailyProgress": 0,
                        // Type: integer:int32
                        "dailyLimit": 0,
                        // Type: integer:int32
                        "weeklyProgress": 0,
                        // Type: integer:int32
                        "weeklyLimit": 0,
                        // Type: integer:int32
                        "currentProgress": 0,
                        // Type: integer:int32
                        "level": 0,
                        // Type: integer:int32
                        "levelCap": 0,
                        // Type: integer:int32
                        "stepIndex": 0,
                        // Type: integer:int32
                        "progressToNextLevel": 0,
                        // Type: integer:int32
                        "nextLevelAt": 0
                    }
                },
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[SingleComponentResponse&lt;Destiny.Entities.Vendors.DestinyVendorCategoriesComponent&gt;|SingleComponentResponse-Destiny-Entities-Vendors-DestinyVendorCategoriesComponent-]]
            "categories": {
                // Type: [[Destiny.Entities.Vendors.DestinyVendorCategoriesComponent|Destiny-Entities-Vendors-DestinyVendorCategoriesComponent]]
                "data": {
                    // Type: [[Destiny.Entities.Vendors.DestinyVendorCategory|Destiny-Entities-Vendors-DestinyVendorCategory]][]
                    "categories": [
                       // Type: [[Destiny.Entities.Vendors.DestinyVendorCategory|Destiny-Entities-Vendors-DestinyVendorCategory]]
                        {
                            // Type: integer:int32
                            "categoryIndex": 0,
                            // Type: integer:int32[]
                            "itemIndexes": [
                               // Type: integer:int32
                                0
                            ]
                        }
                    ]
                },
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DictionaryComponentResponse&lt;int32,Destiny.Entities.Vendors.DestinyVendorSaleItemComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Vendors-DestinyVendorSaleItemComponent-]]
            "sales": {
                // Type: Dictionary<integer:int32,[[Destiny.Entities.Vendors.DestinyVendorSaleItemComponent|Destiny-Entities-Vendors-DestinyVendorSaleItemComponent]]>
                "data": {},
                // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                "privacy": 0
            },
            // Type: [[DestinyItemComponentSet&lt;int32&gt;|DestinyItemComponentSet-int32-]]
            "items": {
                // Type: [[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemInstanceComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemInstanceComponent-]]
                "instances": {
                    // Type: Dictionary<integer:int32,[[Destiny.Entities.Items.DestinyItemInstanceComponent|Destiny-Entities-Items-DestinyItemInstanceComponent]]>
                    "data": {},
                    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                    "privacy": 0
                },
                // Type: [[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemObjectivesComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemObjectivesComponent-]]
                "objectives": {
                    // Type: Dictionary<integer:int32,[[Destiny.Entities.Items.DestinyItemObjectivesComponent|Destiny-Entities-Items-DestinyItemObjectivesComponent]]>
                    "data": {},
                    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                    "privacy": 0
                },
                // Type: [[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemPerksComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemPerksComponent-]]
                "perks": {
                    // Type: Dictionary<integer:int32,[[Destiny.Entities.Items.DestinyItemPerksComponent|Destiny-Entities-Items-DestinyItemPerksComponent]]>
                    "data": {},
                    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                    "privacy": 0
                },
                // Type: [[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemRenderComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemRenderComponent-]]
                "renderData": {
                    // Type: Dictionary<integer:int32,[[Destiny.Entities.Items.DestinyItemRenderComponent|Destiny-Entities-Items-DestinyItemRenderComponent]]>
                    "data": {},
                    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                    "privacy": 0
                },
                // Type: [[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemStatsComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemStatsComponent-]]
                "stats": {
                    // Type: Dictionary<integer:int32,[[Destiny.Entities.Items.DestinyItemStatsComponent|Destiny-Entities-Items-DestinyItemStatsComponent]]>
                    "data": {},
                    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                    "privacy": 0
                },
                // Type: [[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemSocketsComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemSocketsComponent-]]
                "sockets": {
                    // Type: Dictionary<integer:int32,[[Destiny.Entities.Items.DestinyItemSocketsComponent|Destiny-Entities-Items-DestinyItemSocketsComponent]]>
                    "data": {},
                    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                    "privacy": 0
                },
                // Type: [[DictionaryComponentResponse&lt;int32,Destiny.Entities.Items.DestinyItemTalentGridComponent&gt;|DictionaryComponentResponse-int32-Destiny-Entities-Items-DestinyItemTalentGridComponent-]]
                "talentGrids": {
                    // Type: Dictionary<integer:int32,[[Destiny.Entities.Items.DestinyItemTalentGridComponent|Destiny-Entities-Items-DestinyItemTalentGridComponent]]>
                    "data": {},
                    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                    "privacy": 0
                },
                // Type: [[DictionaryComponentResponse&lt;uint32,Destiny.Components.Items.DestinyItemPlugComponent&gt;|DictionaryComponentResponse-uint32-Destiny-Components-Items-DestinyItemPlugComponent-]]
                "plugStates": {
                    // Type: Dictionary<integer:uint32,[[Destiny.Components.Items.DestinyItemPlugComponent|Destiny-Components-Items-DestinyItemPlugComponent]]>
                    "data": {},
                    // Type: [[Components.ComponentPrivacySetting|Components-ComponentPrivacySetting]]
                    "privacy": 0
                }
            }
        }
    ],
    // Type: [[Exceptions.PlatformErrorCodes|Exceptions-PlatformErrorCodes]]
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
1. https://bungie-net.github.io/multi/operation_get_Destiny2-GetVendors.html#operation_get_Destiny2-GetVendors
