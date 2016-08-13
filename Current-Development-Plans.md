### This page was created during development - a migration process to turn this into full and more appropriate documentation is required

## Image Resizing
- During the upload process
- Upload both a thumbnail and medium (resized) version of the uploaded images.
- Maintain aspect ratio by fixing height and allowing width to be calculated by resizing process
- Thumbnail H:70px, Medium H:768px


## Editor UI

SceneGraph Document
- Structured Document allowing generation and embedded storage of a node list suitable for automation of creating D3 graphs for sceneGroups
- Collection of generic nodes

SceneGraph Generic Node Document
Thinking of a generic node structure
- type
- parentRelationships
- childRelationships (* not required by D3 - may maintain for completeness)
- _id

```javascript
node {
     type: [ Scene, Theme, City, Root|GraphTheme{City, Movement, People - Hardcoded for now}],
     parentRelationships: [ collection of node _ids],
     childRelationships: [ collection of node _ids],
     _id: node id ?
    }
```
### Proposed Structure within the MediaPlaybackFramework UI

Using the generic node structure within the SceneGraph document might look something like (more examples afterwards)

```javascript

var sceneGraph = {
    graphTheme1: {
        city1: {
            nodes: [
                {
                    _id: "",
                    type: "",
                    parentNodeIds: [

                    ],
                    childNodeIds: [

                    ]
                }, {
                    _id: "",
                    type: "",
                    parentNodeIds: [

                    ],
                    childNodeIds: [

                    ]
                }
            ]
        },
        city2: {
            nodes: [
                {},{} //detail excluded
            ]
        },
        city3: {
            nodes: [
                {},{} //detail excluded
            ]
        },
        city4: {
            nodes: [
                {},{} //detail excluded
            ]
        },
        city5: {
            nodes: [
                {},{} //detail excluded
            ]
        },
        city6: {
            nodes: [
                {},{} //detail excluded
            ]
        }
    },
    graphTheme2: {
        city1: {}, //detail excluded
        city2: {}, //detail excluded
        city3: {}, //detail excluded
        city4: {}, //detail excluded
        city5: {}, //detail excluded
        city6: {} //detail excluded
    },
    graphTheme3: {
        city1: {}, //detail excluded
        city2: {}, //detail excluded
        city3: {}, //detail excluded
        city4: {}, //detail excluded
        city5: {}, //detail excluded
        city6: {} //detail excluded
    }
};
```

* Lots of freedom for students to understand or develop an understanding of creating both types of relationships discussed (hierarchical/relationship and association)
* We might have to make a trade off using such a generic structure, being that the structure could allow for bad graphs to be generated.  How ever I think this may actually be a benefit with a University environment for the students.

Another option of what it might look like - using an entirely flat structure - similarly to RDF

### Proposed output structure for drawing the graph

``` javascript
var sceneGraphNodes = [
    {
        type: "root",
        _id: "graphTheme1",
        parentNodeIds: [
            
        ],
        childNodeIds: [
            "city1", "city2", "city3", "city4", "city5", "city6"
        ]
    }, {
        type: "city",
        _id: "city1",
        parentNodeIds: [
            "graphTheme1","graphTheme2","graphTheme3"
        ],
        childNodeIds: [
            "theme1", "theme2"
        ]
    }
];
```


## Worked on basic input, structure and output nodes for development purposes

# See Mock Data Page for more comprehensive examples

```javascript
//Two hand crafted scenes with a number of scenes
var scenes = [
    {
        'name': name,
        'maximumOnScreen': {
            'image': 3,
            'text': 1,
            'video': 1,
            'audio': 1
        },
        'displayDuration': 10,
        'displayInterval': 3,
        'transitionDuration': 1.4,
        'themes': {
            "ThemeArt": ",,",
            "ThemeGreat": ",,",
            "ThemeBikes": ",,",
            "ThemeDisruption": ",,",
            "ThemeHappy": ",,",
            "ThemeGraduation": ",,"
        },
        'style': {
            'backgroundColor': 'black'
        },
        'scene': []
    },{
        'name': name,
        'maximumOnScreen': {
            'image': 3,
            'text': 1,
            'video': 1,
            'audio': 1
        },
        'displayDuration': 10,
        'displayInterval': 3,
        'transitionDuration': 1.4,
        'themes': {
            "ThemeRainy": ",,",
            "ThemeGreen": ",,",
            "ThemeBusy": ",,",
            "ThemeTrams": ",,",
            "ThemeCars": ",,",
            "ThemeHappy": ",,"
        },
        'style': {
            'backgroundColor': 'black'
        },
        'scene': []
    }
];

//Full union of themes from scenes
var fullThemesFromScenes = [
    "ThemeArt","ThemeGreat","ThemeRainy","ThemeBikes","ThemeGreen","ThemeTrams","ThemeDisruption","ThemeHappy","ThemeBusy","ThemeGraduation","ThemeCars"
];

//Union of themes with excludes (to mimic user excluding a theme) [ ThemeGraduation, ThemeCars ] excluded
var themesFromScenesWithExcludes = [
    "ThemeArt","ThemeGreat","ThemeRainy","ThemeBikes","ThemeGreen","ThemeTrams","ThemeDisruption","ThemeHappy","ThemeBusy"
];


//Basics of structure for the scene graph - in the implementation more state is required such as the scene list that was used to generate the sceneGraph
var sceneGraph = {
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

//Purely a place holder for a theme node
var emptyThemeNode = {
    type: "Theme",
    id: "",
    name: "",
    parentRelationshipIds: [],
    childRelationshipIds: []
};

//OPTION 1: The output nodes we can give to D3 - Each theme is parented to a city node,
// these city nodes are children of each of the graphThemes - this may hide the connection of the child of the city node to which graph theme they are to be applied too.
// We discussed both options - OPTION 1 was chosen, we do not need the links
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


//OPTION 2 - Scene Graph nodes with unique city nodes per graph theme - Was proposed but we do not need the verbose nature of duplication of cities per GraphTheme
var sceneGraphNodesWithUniqueCityForEachGraphTheme = [
    {
        type: "Theme",
        id: "ThemeBusy",
        name: "ThemeBusy",
        parentRelationshipIds: [
            "PeopleManchesterCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeHappy",
        name: "ThemeHappy",
        parentRelationshipIds: [
            "PeopleChicagoCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeDisruption",
        name: "ThemeDisruption",
        parentRelationshipIds: [
            "MovementManchesterCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeTrams",
        name: "ThemeTrams",
        parentRelationshipIds: [
            "MovementManchesterCity"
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
            "MovementChicagoCity"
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
            "MovementChicagoCity"
        ],
        childRelationshipIds: []
    },
    {
        type: "Theme",
        id: "ThemeRainy",
        name: "ThemeRainy",
        parentRelationshipIds: [
            "CityManchesterCity"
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
            "CityChicagoCity", "CityManchesterCity"
        ],
        childRelationshipIds: [
            "ThemePainting", "ThemePublicAttractions"
        ]
    },
    //graph theme 1
    {
        type: "City",
        _id: "CityManchesterCity",
        name: "Manchester,",
        parentRelationshipIds: [
            "GraphThemeCity", "GraphThemePeople", "GraphThemeMovement"
        ],
        childRelationshipIds: []
    },
    {
        type: "City",
        _id: "CityChicagoCity",
        name: "Chicago,",
        parentRelationshipIds: [
            "GraphThemeCity", "GraphThemePeople", "GraphThemeMovement"
        ],
        childRelationshipIds: []
    },
    //graph theme 2
    {
        type: "City",
        _id: "PeopleManchesterCity",
        name: "Manchester,",
        parentRelationshipIds: [
            "GraphThemeCity", "GraphThemePeople", "GraphThemeMovement"
        ],
        childRelationshipIds: []
    },
    {
        type: "City",
        _id: "PeopleChicagoCity",
        name: "Chicago,",
        parentRelationshipIds: [
            "GraphThemeCity", "GraphThemePeople", "GraphThemeMovement"
        ],
        childRelationshipIds: []
    },
    //graph theme 3
    {
        type: "City",
        _id: "MovementManchesterCity",
        name: "Manchester,",
        parentRelationshipIds: [
            "GraphThemeCity", "GraphThemePeople", "GraphThemeMovement"
        ],
        childRelationshipIds: []
    },
    {
        type: "City",
        _id: "MovementChicagoCity",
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

### Implementation Details - This is the basic changes I've outlined and now implemented for plumbing in a new document into the framework front end wise.
- These are complete, for create and listing the new document.
- See below section for further implementation details

Media Hub Development Plan
- MediaHub will be changed to provide all socket io functionality for managing the named graph which map scenes
- Matching the changes required in MediaPlaybackFrameworks
    - Need similar functionality as scenes for
        - creating a scene group
        - loading a scene group
        - deleting a scene group
        - unsure if we need to provide subscribing to scene group 

MediaPlaybackFrameworks

- Update app-router with the two new routes required
    - scene-groups/? - an index page for listening the scene-groups
    - scene-groups/:id - a show page for a scene-group
- We need to create two new react.js components, for the router to use and also for displaying
    - SceneGroupChooser - scene-group-choose-or-create.jsx
    - SceneGroup - scene-group.jsx
- We are going to have to update
    - hub-send-actions.jsx
        - To include the required functionality, similar to scenes
            - tryCreateSceneGroup
            - loadSceneGroup
            - Not sure on subscribing or unsubscribing but possibly
            - deleteSceneGroup
    - hub-receive-actions
        - To include the required functionality, similar to scenes
            - tryListSceneGroups
            - receiveSceneGroupList
            - receiveSceneGroup
- stores/scene-group-store
    - Main role of this is to hook into the AppDispatching process

With the above completed I think we can start to work out the rest of the task (the main details)
- Will then look at building the react components for actually doing the editing

### Implementation Details - Getting the current SceneGraph prototype UI into the fully fledged project.

SceneGraph UI
- Be able to remove a selected scene
- Scenes list needs to be selectable to display themes and tags
- Theme Union needs to not be harder coded
- Theme Union can include exports

- Store scene graph state in store and into the database
- Store changes to scene graph state
- Adding a scene stores meta data into the document

- Display scene graph structure in list/tree style manor
- Allow themes to be dragged into the graph themes

- Node list export and database save

