## Info
The vendorDefinition holds static information about each vendor found within Destiny. This includes kiosks and the vault.

## Structure
```javascript
vendorDefinition = {
    "summary": {
        "vendorHash": 2021251983,
        "vendorName": "Postmaster",
        "vendorDescription": "Deliveries and messages are left with the Postmaster to be collected by Guardians when their travels bring them home.",
        "vendorIcon": "\/common\/destiny_content\/icons\/17351c68f3748c2bbc5184a7c9b071c7.png",
        "vendorOrder": 220,
        "factionHash": 0, // see FactionDefinition
        "resetIntervalMinutes": 0,
        "resetOffsetMinutes": 960,
        "vendorIdentifier": "VENDOR_POSTMASTER",
        "positionX": 1079,
        "positionY": 775,
        "transitionNodeIdentifier": "TOWER_NODE",
        "visible": true,
        "progressionHash": 0,
        "sellString": "Collect",
        "buyString": "Collect",
        "vendorPortrait": "\/img\/destiny_content\/vendor\/6ebc3811c7eb43eeab8e7e72a2b9c30a.png",
        "vendorBanner": "\/img\/destiny_content\/vendor\/VendorBanner.png",
        "unlockFlagHashes": [
            1011367735 // see UnlockFlagDefinition
        ],
        "enabledUnlockFlagHashes": [
            2678892537 // see UnlockFlagDefinition
        ],
        "mapSectionIdentifier": "SERVICES",
        "mapSectionName": "Services",
        "mapSectionOrder": 5,
        "showOnMap": true,
        "eventHash": 0,
        "vendorCategoryHash": 2,
        "factionName": "House of Judgment",
        "factionIcon": "\/common\/destiny_content\/icons\/4c0f7a70e6f1c6a31f56089648ad9e0a.png",
        "factionDescription": "Defeat enemies in the Prison of Elders to gain notoriety with the House of Judgment.\n\nRaise your standing to unlock better rewards."
    },
    "acceptedItems": [
        {
            "acceptedBucket": 3161908920, // see InventoryBucketDefinition
            "destinationBucket": 0 // see InventoryBucketDefinition
        }
    ],
    "categories": [
        {
            "categoryHash": 2817864944,
            "displayTitle": "",
            "overlayCurrencyItemHash": 0,
            "quantityAvailable": 0,
            "showUnavailableItems": false,
            "hideIfNoCurrency": false,
            "overlayTitle": "",
            "overlayDescription": "",
            "overlayChoice": "",
            "overlayIcon": "\/img\/misc\/missing_icon.png",
            "hasOverlay": false,
            "buyStringOverride": "Accept",
            "disabledDescription": "Already Active"
        }
    ]
}
```