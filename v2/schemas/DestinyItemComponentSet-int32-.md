<span class="wiki-builder">This page was generated with Wiki Builder. Do not change the format!</span>

## Info

* **Type:** object

## Properties
Name | Type | Description
---- | ---- | -----------
instances | [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemInstanceComponent>] | 
objectives | [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemObjectivesComponent>] | 
perks | [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemPerksComponent>] | 
renderData | [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemRenderComponent>] | 
stats | [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemStatsComponent>] | 
sockets | [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemSocketsComponent>] | 
talentGrids | [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemTalentGridComponent>] | 
plugStates | [#/components/schemas/DictionaryComponentResponse<uint32,Destiny.Components.Items.DestinyItemPlugComponent>] | 

## Example
```javascript
{
    // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemInstanceComponent>]
    "instances": {
        // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemInstanceComponent]>
        "data": {},
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemObjectivesComponent>]
    "objectives": {
        // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemObjectivesComponent]>
        "data": {},
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemPerksComponent>]
    "perks": {
        // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemPerksComponent]>
        "data": {},
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemRenderComponent>]
    "renderData": {
        // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemRenderComponent]>
        "data": {},
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemStatsComponent>]
    "stats": {
        // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemStatsComponent]>
        "data": {},
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemSocketsComponent>]
    "sockets": {
        // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemSocketsComponent]>
        "data": {},
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/DictionaryComponentResponse<int32,Destiny.Entities.Items.DestinyItemTalentGridComponent>]
    "talentGrids": {
        // Type: Dictionary<integer:int32,[#/components/schemas/Destiny.Entities.Items.DestinyItemTalentGridComponent]>
        "data": {},
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    },
    // Type: [#/components/schemas/DictionaryComponentResponse<uint32,Destiny.Components.Items.DestinyItemPlugComponent>]
    "plugStates": {
        // Type: Dictionary<integer:uint32,[#/components/schemas/Destiny.Components.Items.DestinyItemPlugComponent]>
        "data": {},
        // Type: [#/components/schemas/Components.ComponentPrivacySetting]
        "privacy": 0
    }
}

```

## References
1. https://bungie-net.github.io/multi/schema_DestinyItemComponentSet-int32-.html#schema_DestinyItemComponentSet-int32-
