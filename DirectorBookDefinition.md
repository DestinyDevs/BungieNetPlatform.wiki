## Info
The directorBookDefinition represents the structure used to feed the home screen (called the Director) in Destiny while sitting in Orbit. At one point, the image assets in this definition could be used to render the Director outside of the game however they are now out of date.

## Structure
```javascript
directorBookDefinition = {
    "bookHash": 2072593726,
    "bookDescription": "[display_description]",
    "nodes": [
        {
            "nodeDefinitionHash": 897974050,
            "styleHash": 3199098480,
            "positionX": 488,
            "positionY": 490,
            "positionZ": 0,
            "activityBundleHashes": [
                1553742942 // see ActivityBundleDefinition
            ],
            "states": [
                {
                    "state": 0,
                    "expression": {
                        "steps": [
                            {
                                "stepOperator": 1,
                                "flagHash": 2388787017,
                                "valueHash": 0,
                                "value": 170
                            }
                        ]
                    }
                }
            ],
            "uiModifier": 3
        }
    ],
    "connections": [
        {
            "sourceNodeIndex": 9,
            "destinationNodeIndex": 2
        }
    ],
    "bookIdentifier": "BOOK_PVP_2",
    "visible": false,
    "isOverview": false,
    "transitionNodes": [
        {
            "identifier": "TOWER_NODE",
            "positionX": 649,
            "positionY": 258,
            "transitionBookHash": 0,
            "transitionType": 1,
            "width": 490,
            "height": 490,
            "parallaxIndex": 5,
            "imagePath": "\/img\/theme\/destiny\/bgs\/bg_director_planet_tower.jpg",
            "alphaImagePath": "\/img\/theme\/destiny\/bgs\/bg_director_planet_tower_alpha.jpg",
            "destinationBackgroundImagePath": "",
            "destinationDetailImagePath": "",
            "destinationContextImagePath": "",
            "label": "Tower",
            "tileMap": {
                "tileImages": [],
                "numColumns": 6,
                "numRows": 4,
                "tileWidth": 320,
                "tileHeight": 270
            },
            "mapImage": "images\/destiny_content\/Director\/Tower\/Director_Tower_f5ea90920f1d497d8b00cced4f5211ee.jpg"
        }
    ],
    "notificationNodes": {
        "TOWER_NODE": [
            {
                "identifier": "TOWER_GENERAL",
                "transitionNodeIdentifier": "TOWER_NODE",
                "positionX": 233,
                "positionY": 140,
                "width": 30,
                "height": 30,
                "backgroundImagePath": "",
                "showCount": true,
                "activityBundleHashes": [
 
                ],
                "vendorHashes": [
                    4096191117, // see VendorDefinition
                ]
            }
        ],
        "BOOK_OVERVIEW_NODE_COSMODROME": [
            {
                "identifier": "COSMO_GENERAL",
                "transitionNodeIdentifier": "BOOK_OVERVIEW_NODE_COSMODROME",
                "positionX": 254,
                "positionY": 43,
                "width": 30,
                "height": 30,
                "backgroundImagePath": "",
                "showCount": true,
                "activityBundleHashes": [
                    3645919501 // see ActivityBundleDefinition
                ],
                "vendorHashes": [
                    4096191117 // see VendorDefinition 
                ]
            }
        ],
        "BOOK_OVERVIEW_NODE_MOON": [
            {
                "identifier": "MOON_GENERAL",
                "transitionNodeIdentifier": "BOOK_OVERVIEW_NODE_MOON",
                "positionX": 300,
                "positionY": 110,
                "width": 30,
                "height": 30,
                "backgroundImagePath": "",
                "showCount": true,
                "activityBundleHashes": [
                    149381097 // see ActivityBundleDefinition
                ],
                "vendorHashes": [
                    4096191117 // see VendorDefinition 
                ]
            }
        ],
        "BOOK_OVERVIEW_NODE_VENUS": [
            {
                "identifier": "VENUS_GENERAL",
                "transitionNodeIdentifier": "BOOK_OVERVIEW_NODE_VENUS",
                "positionX": 364,
                "positionY": 360,
                "width": 30,
                "height": 30,
                "backgroundImagePath": "",
                "showCount": true,
                "activityBundleHashes": [
                    2474598319 // see ActivityBundleDefinition
                ],
                "vendorHashes": [
                    4096191117 // see VendorDefinition 
                ]
            }
        ],
        "BOOK_OVERVIEW_NODE_MARS": [
            {
                "identifier": "MARS_GENERAL",
                "transitionNodeIdentifier": "BOOK_OVERVIEW_NODE_MARS",
                "positionX": 124,
                "positionY": 390,
                "width": 30,
                "height": 30,
                "backgroundImagePath": "",
                "showCount": true,
                "activityBundleHashes": [
                    2474598319 // see ActivityBundleDefinition
                ],
                "vendorHashes": [
                    4096191117 // see VendorDefinition 
                ]
            }
        ],
        "BOOK_OVERVIEW_NODE_REEF": [
            {
                "identifier": "REEF_GENERAL",
                "transitionNodeIdentifier": "BOOK_OVERVIEW_NODE_REEF",
                "positionX": 209,
                "positionY": 267,
                "width": 30,
                "height": 30,
                "backgroundImagePath": "",
                "showCount": true,
                "activityBundleHashes": [
                    2474598319 // see ActivityBundleDefinition
                ],
                "vendorHashes": [
                    4096191117 // see VendorDefinition 
                ]
            }
        ]
    },
    "urlFriendlyName": "PVP2",
    "imagePaths": [
        ""
    ],
    "isDefaultExpression": {
        "steps": []
    },
    "isVisibleExpression": {
        "steps": [
            {
                "stepOperator": 1,
                "flagHash": 106053676,
                "valueHash": 0,
                "value": 824
            }
        ]
    },
    "destinationHash": 0,
    "tileMap": {
        "tileImages": [
            "images\/destiny_content\/Director\/Earth\/DirectorMap_Earth_00.jpg"
        ],
        "numColumns": 6,
        "numRows": 4,
        "tileWidth": 320,
        "tileHeight": 270
    },
    "mapImage": "images\/destiny_content\/Director\/Earth\/Director_Earth_daa45cf5248a4446a8eb60463bc40cbe.jpg",
    "bookName": "The Crucible",
    "bookNumber": "Hone your skills and win glory in battle against other Guardians."
}
```