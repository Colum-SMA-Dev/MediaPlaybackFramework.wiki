# Mock Data for Scene Graph generation for D3 graphing

## Previous data set

``` javascript

/**
 * Old mock data
 * @type {{city: {chicago: {ThemeArt: {ThemePainting: {}, ThemePublicAttractions: {ThemeGallery: {}}}, ThemeGreat: {}}, manchester: {ThemeArt: {}, ThemeRainy: {}}}, movement: {chicago: {ThemeBikes: {}, ThemeGreen: {ThemeElectricBus: {}}}, manchester: {ThemeTrams: {}, ThemeDisruption: {}}}, people: {chicago: {ThemeHappy: {}}, manchester: {ThemeBusy: {}}}}}
 */
var oldSceneGraph = {
    city: {
        chicago: {
            "ThemeArt": {
                "ThemePainting": {

                },
                "ThemePublicAttractions": {
                    "ThemeGallery": {

                    }
                }
            },
            "ThemeGreat": {}
        },
        manchester: {
            "ThemeArt": {},
            "ThemeRainy": {}
        }
    },
    movement: {
        chicago: {
            "ThemeBikes": {

            },
            "ThemeGreen": {
                "ThemeElectricBus": {

                }
            }
        },
        manchester: {
            "ThemeTrams": {

            },
            "ThemeDisruption": {

            }
        }
    },
    people: {
        chicago: {
            "ThemeHappy": {}
        },
        manchester: {
            "ThemeBusy": {}
        }
    }
};


var sceneGraphNodesWithSingleCityNodes = [
    {
        type: "Scene",
        id: "Scene2",
        name: "Scene2",
        parentRelationshipIds: [
            "ThemeRainy",
            "ThemeGreen",
            "ThemeBusy",
            "ThemeTrams",
            "ThemeCars",
            "ThemeHappy"
        ],
        childRelationshipIds: []
    },
    {
        type: "Scene",
        id: "Scene1",
        name: "Scene1",
        parentRelationshipIds: [
            "ThemeArt",
            "ThemeGreat",
            "ThemeBikes",
            "ThemeDisruption",
            "ThemeHappy",
            "ThemeGraduation"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeBusy",
        name: "ThemeBusy",
        parentRelationshipIds: [
            "ManchesterCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeHappy",
        name: "ThemeHappy",
        parentRelationshipIds: [
            "ChicagoCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeDisruption",
        name: "ThemeDisruption",
        parentRelationshipIds: [
            "ManchesterCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeTrams",
        name: "ThemeTrams",
        parentRelationshipIds: [
            "ManchesterCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeElectricBus",
        name: "ThemeElectricBus",
        parentRelationshipIds: [
            "ThemeGreen"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeGreen",
        name: "ThemeGreen",
        parentRelationshipIds: [
            "ChicagoCity"
        ],
        childRelationshipIds: [
            "ThemeElectricBus"
        ]
    },
    {
        type: "Theme",
        id: "ThemeBikes",
        name: "ThemeBikes",
        parentRelationshipIds: [
            "ChicagoCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeRainy",
        name: "ThemeRainy",
        parentRelationshipIds: [
            "ManchesterCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeGallery",
        name: "ThemeGallery",
        parentRelationshipIds: [
            "ThemePublicAttractions"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemePublicAttractions",
        name: "ThemePublicAttractions",
        parentRelationshipIds: [
            "ThemeArt"
        ],
        childRelationshipIds: [
            "ThemeGallery"
        ]
    },
    {
        type: "Theme",
        id: "ThemePainting",
        name: "ThemePainting",
        parentRelationshipIds: [
            "ThemeArt"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeArt",
        name: "ThemeArt",
        parentRelationshipIds: [
            "ChicagoCity", "ManchesterCity"
        ],
        childRelationshipIds: [
            "ThemePainting", "ThemePublicAttractions"
        ]
    },
    {
        type: "City",
        _id: "ManchesterCity",
        name: "Manchester,",
        parentRelationshipIds: [
            "GraphThemeCity", "GraphThemePeople", "GraphThemeMovement"
        ],
        childRelationshipIds: []
    },
    {
        type: "City",
        _id: "ChicagoCity",
        name: "Chicago,",
        parentRelationshipIds: [
            "GraphThemeCity", "GraphThemePeople", "GraphThemeMovement"
        ],
        childRelationshipIds: []
    },
    {
        type: "root", //could also be called GraphTheme
        _id: "GraphThemeCity",
        name: "City",
        parentRelationshipIds: [],
        childRelationshipIds: []
    },
    {
        type: "root", //could also be called GraphTheme
        _id: "GraphThemePeople",
        name: "People",
        parentRelationshipIds: [],
        childRelationshipIds: []
    },
    {
        type: "root", //could also be called GraphTheme
        _id: "GraphThemeMovement",
        name: "Movement",
        parentRelationshipIds: [],
        childRelationshipIds: []
    }
];
```

## Extended Data Set (can be fully completed for even more comprehensive graphing)

``` javascript 


/**
 * Better data set
 * @type {{name: string, sceneIds: {}, graphThemes: {city: {Waterways: {ThemeWaterFlow: {}, ThemeRain: {}, ThemeFresh: {}}, Chicago: {ThemeArt: {ThemePainting: {}, ThemePublicAttractions: {ThemeGallery: {}}}, ThemeGreat: {}, Waterways: {ThemeWaterFlow: {}, ThemeRain: {}, ThemeFresh: {}}}, Manchester: {ThemeArt: {ThemeMuseam: {}}, Waterways: {ThemeWaterFlow: {}, ThemeRain: {}, ThemeFresh: {}}}, Beijing: {ThemeSmog: {}, ThemeIndustry: {ThemeDanger: {}, ThemeBusy: {}}}, Dalian: {}, KualaLumpur: {}, Seoul: {}, Chengdu: {}, HongKong: {}, Shenyang: {}, Panjin: {}}, people: {Poverty: {ThemeHunger: {}, ThemeFastfood: {}}, Chicago: {ThemetFastfood: {}}, Manchester: {ThemeTakeaways: {}}, Beijing: {ThemeStreetFood: {}}, Dalian: {}, KualaLumpur: {}, Seoul: {}, Chengdu: {}, HongKong: {}, Shenyang: {}, Panjin: {}}, movement: {Transport: {ThemeRoads: {ThemeCars: {}}}, Chicago: {Transport: {ThemeRoads: {ThemeCars: {}}}}, Manchester: {Transport: {ThemeRoads: {ThemeCars: {}}}}, Beijing: {Transport: {ThemeRoads: {ThemeCars: {}}}}, Dalian: {}, KualaLumpur: {}, Seoul: {}, Chengdu: {}, HongKong: {}, Shenyang: {}, Panjin: {}}}}}
 */
/* sceneGraph can be modified to be more complex and fullfilled - I can use my tool to generate nodelists on the fly so let me know if you need me to do this*/
var sceneGraph = {
    'name': "name of graph",
    'sceneIds': {},
    "graphThemes": {
        "city": {
            "Waterways": {
                "ThemeWaterFlow":{},
                "ThemeRain": {},
                "ThemeFresh": {},
            },
            "Chicago": {
                "ThemeArt": {
                    "ThemePainting": {

                    },
                    "ThemePublicAttractions": {
                        "ThemeGallery": {

                        }
                    }
                },
                "ThemeGreat": {},
                "Waterways": {
                    "ThemeWaterFlow":{},
                    "ThemeRain": {},
                    "ThemeFresh": {},
                }
            },
            "Manchester": {
                "ThemeArt": {
                    "ThemeMuseam": {}
                },
                "Waterways": {
                    "ThemeWaterFlow":{},
                    "ThemeRain": {},
                    "ThemeFresh": {},
                }
            },
            "Beijing": {
                "ThemeSmog": {

                },
                "ThemeIndustry": {
                    "ThemeDanger": {},
                    "ThemeBusy": {}
                }
            },
            "Dalian": {

            },
            "KualaLumpur": {

            },
            "Seoul": {

            },
            "Chengdu": {

            },
            "HongKong": {

            },
            "Shenyang": {

            },
            "Panjin": {

            }
        },
        "people": {
            "Poverty": {
                "ThemeHunger": {},
                "ThemeFastfood": {}
            },
            "Chicago": {
                "ThemetFastfood": {},
            },
            "Manchester": {
                "ThemeTakeaways": {}
            },
            "Beijing": {
                "ThemeStreetFood": {}
            },
            "Dalian": {
        
            },
            "KualaLumpur": {
        
            },
            "Seoul": {
        
            },
            "Chengdu": {
        
            },
            "HongKong": {
        
            },
            "Shenyang": {
        
            },
            "Panjin": {
        
            }
        },
        "movement": {
            "Transport": {
                "ThemeRoads": {
                    "ThemeCars": {}
                }
            },
            "Chicago": {
                "Transport": {
                    "ThemeRoads": {
                        "ThemeCars": {}
                    }
                },
            },
            "Manchester": {
                "Transport": {
                    "ThemeRoads": {
                        "ThemeCars": {}
                    }
                },
            },
            "Beijing": {
                "Transport": {
                    "ThemeRoads": {
                        "ThemeCars": {}
                    }
                },
            },
            "Dalian": {
        
            },
            "KualaLumpur": {
        
            },
            "Seoul": {
        
            },
            "Chengdu": {
        
            },
            "HongKong": {
        
            },
            "Shenyang": {
        
            },
            "Panjin": {
        
            }
        }
    }
};

[ { _id: 'city',
    name: 'city',
    type: 'root',
    parentRelationshipIds: [],
    childrenRelationshIds: [] },
  { _id: 'ThemeWaterFlow',
    name: 'ThemeWaterFlow',
    type: 'theme',
    parentRelationshipIds: [ 'Waterways' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeRain',
    name: 'ThemeRain',
    type: 'theme',
    parentRelationshipIds: [ 'Waterways' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeFresh',
    name: 'ThemeFresh',
    type: 'theme',
    parentRelationshipIds: [ 'Waterways' ],
    childrenRelationshIds: [] },
  { _id: 'Waterways',
    name: 'Waterways',
    type: 'city',
    parentRelationshipIds: [ 'city', 'Chicago', 'Manchester' ],
    childrenRelationshIds: [] },
  { _id: 'ThemePainting',
    name: 'ThemePainting',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeArt' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeGallery',
    name: 'ThemeGallery',
    type: 'theme',
    parentRelationshipIds: [ 'ThemePublicAttractions' ],
    childrenRelationshIds: [] },
  { _id: 'ThemePublicAttractions',
    name: 'ThemePublicAttractions',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeArt' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeArt',
    name: 'ThemeArt',
    type: 'theme',
    parentRelationshipIds: [ 'Chicago', 'Manchester' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeGreat',
    name: 'ThemeGreat',
    type: 'theme',
    parentRelationshipIds: [ 'Chicago' ],
    childrenRelationshIds: [] },
  { _id: 'Chicago',
    name: 'Chicago',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeMuseam',
    name: 'ThemeMuseam',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeArt' ],
    childrenRelationshIds: [] },
  { _id: 'Manchester',
    name: 'Manchester',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeSmog',
    name: 'ThemeSmog',
    type: 'theme',
    parentRelationshipIds: [ 'Beijing' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeDanger',
    name: 'ThemeDanger',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeIndustry' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeBusy',
    name: 'ThemeBusy',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeIndustry' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeIndustry',
    name: 'ThemeIndustry',
    type: 'theme',
    parentRelationshipIds: [ 'Beijing' ],
    childrenRelationshIds: [] },
  { _id: 'Beijing',
    name: 'Beijing',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Dalian',
    name: 'Dalian',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'KualaLumpur',
    name: 'KualaLumpur',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Seoul',
    name: 'Seoul',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Chengdu',
    name: 'Chengdu',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'HongKong',
    name: 'HongKong',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Shenyang',
    name: 'Shenyang',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Panjin',
    name: 'Panjin',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'people',
    name: 'people',
    type: 'root',
    parentRelationshipIds: [],
    childrenRelationshIds: [] },
  { _id: 'ThemeHunger',
    name: 'ThemeHunger',
    type: 'theme',
    parentRelationshipIds: [ 'Poverty' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeFastfood',
    name: 'ThemeFastfood',
    type: 'theme',
    parentRelationshipIds: [ 'Poverty' ],
    childrenRelationshIds: [] },
  { _id: 'Poverty',
    name: 'Poverty',
    type: 'city',
    parentRelationshipIds: [ 'people' ],
    childrenRelationshIds: [] },
  { _id: 'ThemetFastfood',
    name: 'ThemetFastfood',
    type: 'theme',
    parentRelationshipIds: [ 'Chicago' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeTakeaways',
    name: 'ThemeTakeaways',
    type: 'theme',
    parentRelationshipIds: [ 'Manchester' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeStreetFood',
    name: 'ThemeStreetFood',
    type: 'theme',
    parentRelationshipIds: [ 'Beijing' ],
    childrenRelationshIds: [] },
  { _id: 'movement',
    name: 'movement',
    type: 'root',
    parentRelationshipIds: [],
    childrenRelationshIds: [] },
  { _id: 'ThemeCars',
    name: 'ThemeCars',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeRoads' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeRoads',
    name: 'ThemeRoads',
    type: 'theme',
    parentRelationshipIds: [ 'Transport' ],
    childrenRelationshIds: [] },
  { _id: 'Transport',
    name: 'Transport',
    type: 'city',
    parentRelationshipIds: [ 'movement', 'Chicago', 'Manchester', 'Beijing' ],
    childrenRelationshIds: [] } ]

```


## Latest Data Set ##
``` javascript 

[ { _id: 'city',
    name: 'city',
    type: 'root',
    parentRelationshipIds: [],
    childrenRelationshIds: [] },
  { _id: 'ThemeWaterFlow',
    name: 'ThemeWaterFlow',
    type: 'theme',
    parentRelationshipIds: [ 'Waterways' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeRain',
    name: 'ThemeRain',
    type: 'theme',
    parentRelationshipIds: [ 'Waterways' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeFresh',
    name: 'ThemeFresh',
    type: 'theme',
    parentRelationshipIds: [ 'Waterways' ],
    childrenRelationshIds: [] },
  { _id: 'Waterways',
    name: 'Waterways',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'city', 'Chicago', 'Manchester' ],
    childrenRelationshIds: [] },
  { _id: 'ThemePainting',
    name: 'ThemePainting',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeArt' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeGallery',
    name: 'ThemeGallery',
    type: 'theme',
    parentRelationshipIds: [ 'ThemePublicAttractions' ],
    childrenRelationshIds: [] },
  { _id: 'ThemePublicAttractions',
    name: 'ThemePublicAttractions',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeArt' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeArt',
    name: 'ThemeArt',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'Chicago', 'Manchester' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeGreat',
    name: 'ThemeGreat',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'Chicago' ],
    childrenRelationshIds: [] },
  { _id: 'Chicago',
    name: 'Chicago',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeMuseam',
    name: 'ThemeMuseam',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeArt' ],
    childrenRelationshIds: [] },
  { _id: 'Manchester',
    name: 'Manchester',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeSmog',
    name: 'ThemeSmog',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'Beijing' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeDanger',
    name: 'ThemeDanger',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeIndustry' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeBusy',
    name: 'ThemeBusy',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeIndustry' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeIndustry',
    name: 'ThemeIndustry',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'Beijing' ],
    childrenRelationshIds: [] },
  { _id: 'Beijing',
    name: 'Beijing',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Dalian',
    name: 'Dalian',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'KualaLumpur',
    name: 'KualaLumpur',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Seoul',
    name: 'Seoul',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Chengdu',
    name: 'Chengdu',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'HongKong',
    name: 'HongKong',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Shenyang',
    name: 'Shenyang',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'Panjin',
    name: 'Panjin',
    type: 'city',
    parentRelationshipIds: [ 'city', 'people', 'movement' ],
    childrenRelationshIds: [] },
  { _id: 'people',
    name: 'people',
    type: 'root',
    parentRelationshipIds: [],
    childrenRelationshIds: [] },
  { _id: 'ThemeHunger',
    name: 'ThemeHunger',
    type: 'theme',
    parentRelationshipIds: [ 'Poverty' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeFastfood',
    name: 'ThemeFastfood',
    type: 'theme',
    parentRelationshipIds: [ 'Poverty' ],
    childrenRelationshIds: [] },
  { _id: 'Poverty',
    name: 'Poverty',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'people' ],
    childrenRelationshIds: [] },
  { _id: 'ThemetFastfood',
    name: 'ThemetFastfood',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'Chicago' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeTakeaways',
    name: 'ThemeTakeaways',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'Manchester' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeStreetFood',
    name: 'ThemeStreetFood',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'Beijing' ],
    childrenRelationshIds: [] },
  { _id: 'movement',
    name: 'movement',
    type: 'root',
    parentRelationshipIds: [],
    childrenRelationshIds: [] },
  { _id: 'ThemeCars',
    name: 'ThemeCars',
    type: 'theme',
    parentRelationshipIds: [ 'ThemeRoads' ],
    childrenRelationshIds: [] },
  { _id: 'ThemeRoads',
    name: 'ThemeRoads',
    type: 'theme',
    parentRelationshipIds: [ 'Transport' ],
    childrenRelationshIds: [] },
  { _id: 'Transport',
    name: 'Transport',
    type: 'subgraphtheme',
    parentRelationshipIds: [ 'movement', 'Chicago', 'Manchester', 'Beijing' ],
    childrenRelationshIds: [] } ]
```