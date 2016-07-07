## Image Resizing
- During the upload process
- Upload both a thumbnail and medium (resized) version of the uploaded images.
- Maintain aspect ratio by fixing height and allowing width to be calculated by resizing process
- Thumbnail H:70px, Medium H:768px


## Editor UI

SceneGraph Document
- Collection of generic nodes

SceneGraph Generic Node Document
Thinking of a generic node structure
- type
- parentRelationships
- childRelationships
- _id

```javascript
node {
     type: [ Scene, Theme, City, Root{City, Movement, People}],
     parentRelationships: [ collection of node _ids],
     childRelationships: [ collection of node _ids],
     _id: node id ?
    }
```

Using the generic node structure within the SceneGraph document might look something like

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
    }
};

```



### Implementation Details - This is the basic changes I've outlined and now implemented for plumbing in a new document into the framework front end wise 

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