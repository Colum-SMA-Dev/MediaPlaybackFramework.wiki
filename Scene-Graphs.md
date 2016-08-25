## Scene Graph Terminology

**Scene Graph** -  A document that maps meta data against a root scene graph document, allowing scenes to be meta mapped across the document.

**Root Scene Graph Document** - The base document that all new scene graphs created will start off as.  The current one implemented is from the GDC 2016 event.

**Root Node** - A root node if the highest level node within a scene graph.  For GDC 2016 - 3 Root nodes were used [City, People, Movement].

**City Node** - A city node are children for root nodes.  For GDC 2016 - 10 city nodes were used and hardcoded within the root scene graph document.

**Graph Theme (G-Theme)** - G-Themes are intended to be children to root nodes.  G-Themes are high level meta themes to create common and unusual.

**Scene Themes (S-Theme)** - Scene themes are imported from the scenes selected for the scene graph.  S-Themes allow the themes to be mapped to G-Themes.  For GDC 2016 this is the start of the main user driven functionality.

## Scene Graph GDC
- Hard coded root document, with set root, city and g-theme nodes.
- A city login is required for document creation due to s-themes auto mapping to appropriate city node based off login
- G-Themes can’t be mapped in the tool, which was a decision made and can be easily changed to make the tool more generic

**__Basics steps for created a scene graph__**

- Create new scene graph [ http://uos-sceneeditor.azurewebsites.net/#/scenegraphs ]
- Using the scene list drop down, add scenes
    - When each scene is added, the S-Themes are adding into the theme union list ready for meta mapping
    - Each S-Theme of the scene is also default meta mapped to the appropriate city node
- S-Theme can be mapped against G-Theme nodes using drag and drop functionality

Each operation that adds or modifies a Scene Graph Document will trigger the save functionality, to store the document.
- Part of this process is also to export a node list that is suitable for the graphing technology to draw out the graph.

## Implementation details within the framework and services for media frameworks

MediaPlaybackFramework
- The UI tools and document create exists within the react application.

MediaHub
- The web socket service provides the functionality to load, save and update the scene graph documents.
- The same pattern was used for scene graphs compared to singular scenes



## Scene Graph Root Document

As explained above, the root document is used for all scene graph documents.  The GDC event specified a lot of relationships.

Document Structure
- Name: Allows a user friendly name to be set.  Currently the name is set at runtime of creation of a document and cannot be edited.
- sceneIds: Stores a set of scene ids that have been added to the document.  UI allows insertion and removal.  When a scene is added or removed, each STheme (theme key within the scene.themes object) to be automatically mapped to each GTheme of the appropriate city node.  The City node is calculated based off the login.  This was implemented directly for GDC and causes problems for the admin login as it is not associated with a city.

- graphThemes: holds node objects to allow relationships to be created.  

Each nodes structure follows this design
``` javascript

'key' : {
   'type': document | root | gtheme | stheme | scene,
   'children': { }
}

```

This is the core of the documents creation, this was designed to suit UI development.  This structure is used later within the document and document processing.

- ExcludedThemes: A set of SThemes that are excluded to be removed from the document.  When a STheme is excluded, the automatic mapping of SThemes to city node per scene can be updated, with the excluded theme removed.

- NodeList: The output format for the d3 graph generation.  A clear distinction has been made to provide a second format (effectively) of the graphTheme property that is more suitable and in line with graphing technology.

``` javascript

var sceneGraph = {
            'name': name,
            'sceneIds': {},
            "graphThemes": {
                type: "document",
                children: {
                    "city": {
                        type: "root",
                        children: {
                            "Entertainment": {
                                type: "gtheme",
                                children: {}
                            },
                            "Tradition": {
                                type: "gtheme",
                                children: {}
                            },
                            "Bonds": {
                                type: "gtheme",
                                children: {}
                            },
                            "Cuisine": {
                                type: "gtheme",
                                children: {}
                            },
                            "Diversity": {
                                type: "gtheme",
                                children: {}
                            },
                            "Landscape": {
                                type: "gtheme",
                                children: {}
                            },
                            "Politics": {
                                type: "gtheme",
                                children: {}
                            },
                            "Transportation System": {
                                type: "gtheme",
                                children: {}
                            },
                            "Native Performance": {
                                type: "gtheme",
                                children: {}
                            },
                            "Night Market": {
                                type: "gtheme",
                                children: {}
                            },
                            "Green Initiative": {
                                type: "gtheme",
                                children: {}
                            },
                            "Changes": {
                                type: "gtheme",
                                children: {}
                            },
                            "Technology": {
                                type: "gtheme",
                                children: {}
                            },
                            "Landmarks": {
                                type: "gtheme",
                                children: {}
                            },
                            "Signage": {
                                type: "gtheme",
                                children: {}
                            },
                            "Historical Events": {
                                type: "gtheme",
                                children: {}
                            },
                            "Nature": {
                                type: "gtheme",
                                children: {}
                            },
                            "Sound Of Cities": {
                                type: "gtheme",
                                children: {}
                            },
                            "Fusion Of Culture": {
                                type: "gtheme",
                                children: {}
                            },
                            "Chicago": {
                                type: "city",
                                children: {}
                            },
                            "Manchester": {
                                type: "city",
                                children: {}
                            },
                            "Beijing": {
                                type: "city",
                                children: {}
                            },
                            "Dalian": {
                                type: "city",
                                children: {}
                            },
                            "KualaLumpur": {
                                type: "city",
                                children: {}
                            },
                            "Seoul": {
                                type: "city",
                                children: {}
                            },
                            "Chengdu": {
                                type: "city",
                                children: {}
                            },
                            "HongKong": {
                                type: "city",
                                children: {}
                            },
                            "Shenyang": {
                                type: "city",
                                children: {}
                            },
                            "Panjin": {
                                type: "city",
                                children: {}
                            }
                        }
                    },
                    "people": {
                        type: "root",
                        children: {
                            "Conflict": {
                                type: "gtheme",
                                children: {}
                            },
                            "Waterway": {
                                type: "gtheme",
                                children: {}
                            },
                            "Sports": {
                                type: "gtheme",
                                children: {}
                            },
                            "Culture": {
                                type: "gtheme",
                                children: {}
                            },
                            "PaceOfLife": {
                                type: "gtheme",
                                children: {}
                            },
                            "Art": {
                                type: "gtheme",
                                children: {}
                            },
                            "Migration": {
                                type: "gtheme",
                                children: {}
                            },
                            "Entertainment": {
                                type: "gtheme",
                                children: {}
                            },
                            "Tradition": {
                                type: "gtheme",
                                children: {}
                            },
                            "Bonds": {
                                type: "gtheme",
                                children: {}
                            },
                            "Cuisine": {
                                type: "gtheme",
                                children: {}
                            },
                            "Diversity": {
                                type: "gtheme",
                                children: {}
                            },
                            "Landscape": {
                                type: "gtheme",
                                children: {}
                            },
                            "Politics": {
                                type: "gtheme",
                                children: {}
                            },
                            "Students Life": {
                                type: "gtheme",
                                children: {}
                            },
                            "Fusion Of Language": {
                                type: "gtheme",
                                children: {}
                            },
                            "Workforce": {
                                type: "gtheme",
                                children: {}
                            },
                            "Aging Society": {
                                type: "gtheme",
                                children: {}
                            },
                            "Youth Trends": {
                                type: "gtheme",
                                children: {}
                            },
                            "Cross Culture": {
                                type: "gtheme",
                                children: {}
                            },
                            "Chicago": {
                                type: "city",
                                children: {}
                            },
                            "Manchester": {
                                type: "city",
                                children: {}
                            },
                            "Beijing": {
                                type: "city",
                                children: {}
                            },
                            "Dalian": {
                                type: "city",
                                children: {}
                            },
                            "KualaLumpur": {
                                type: "city",
                                children: {}
                            },
                            "Seoul": {
                                type: "city",
                                children: {}
                            },
                            "Chengdu": {
                                type: "city",
                                children: {}
                            },
                            "HongKong": {
                                type: "city",
                                children: {}
                            },
                            "Shenyang": {
                                type: "city",
                                children: {}
                            },
                            "Panjin": {
                                type: "city",
                                children: {}
                            }
                        }
                    },
                    "movement": {
                        type: "root",
                        children: {
                            "Conflict": {
                                type: "gtheme",
                                children: {}
                            },
                            "Waterway": {
                                type: "gtheme",
                                children: {}
                            },
                            "Sports": {
                                type: "gtheme",
                                children: {}
                            },
                            "Culture": {
                                type: "gtheme",
                                children: {}
                            },
                            "PaceOfLife": {
                                type: "gtheme",
                                children: {}
                            },
                            "Art": {
                                type: "gtheme",
                                children: {}
                            },
                            "Migration": {
                                type: "gtheme",
                                children: {}
                            },
                            "Transportation System": {
                                type: "gtheme",
                                children: {}
                            },
                            "Native Performance": {
                                type: "gtheme",
                                children: {}
                            },
                            "Night Market": {
                                type: "gtheme",
                                children: {}
                            },
                            "Green Initiative": {
                                type: "gtheme",
                                children: {}
                            },
                            "Changes": {
                                type: "gtheme",
                                children: {}
                            },
                            "Technology": {
                                type: "gtheme",
                                children: {}
                            },
                            "Evolution": {
                                type: "gtheme",
                                children: {}
                            },
                            "Vitality": {
                                type: "gtheme",
                                children: {}
                            },
                            "Travel": {
                                type: "gtheme",
                                children: {}
                            },
                            "Performance": {
                                type: "gtheme",
                                children: {}
                            },
                            "Night Life": {
                                type: "gtheme",
                                children: {}
                            },
                            "Traffic": {
                                type: "gtheme",
                                children: {}
                            },
                            "Chicago": {
                                type: "city",
                                children: {}
                            },
                            "Manchester": {
                                type: "city",
                                children: {}
                            },
                            "Beijing": {
                                type: "city",
                                children: {}
                            },
                            "Dalian": {
                                type: "city",
                                children: {}
                            },
                            "KualaLumpur": {
                                type: "city",
                                children: {}
                            },
                            "Seoul": {
                                type: "city",
                                children: {}
                            },
                            "Chengdu": {
                                type: "city",
                                children: {}
                            },
                            "HongKong": {
                                type: "city",
                                children: {}
                            },
                            "Shenyang": {
                                type: "city",
                                children: {}
                            },
                            "Panjin": {
                                type: "city",
                                children: {}
                            }
                        }
                    }
                }
            },
            'excludedThemes': {},
            'nodeList': []
        };

```


### Generating a merged scene graph 

The merged scene graph concept was created from the GDC 2016 event.  A merged scene graph is the process in which a number of small scene graphs are merged.

The merge process was done (for rapid development) to merge the D3 node list - stored in the document using the key nodeList.  Each scene graphs node list can be merged effectively by using id, type and children.  Children for the same nodes id are merged.
Rationale for rapid development: By using the node list, the current graph editing process can remain solely responsible for maintaining an up to date.  The node list merging process then does not require any access for anything

The current process to merge graphs is partially a manual process.

Within the repository/test folder - a test-node-export-for-scene-graph.js file exists, this includes all the non manual work for merging a scene graph document.

Steps to create a merged scene graph document.

1. Access the database to create a javascript list of each of the scene graph documents for merging [( see test-node-export-for-scene-graph.js var sceneGraphs = [] )]

2. You can run this script piping the output the a singular file

3. The output is a merged list for property nodeList

#### Suggestions for gathering data for merging

* Use a database client to obtain the scene graphs for merging.
** Example database command 

```javascript
db.getCollection('mediaSceneGraphs').find({name : { $in: [/New HK_Scene/,/Shenyang-final demo/,/PANJIN-new/,/KL_SceneGraph03/,/SEOUL/,/Chengdu demo2/,/dalian-demo-test/,/Beijing_SceneGraph/,/CHI scenegraph/,/Manchester Final/] }})
```

### Scene Graph Document UI

![](https://github.com/Colum-SMA-Dev/MediaPlaybackFramework/blob/master/docs/BasicSceneEditorUIImplementation.png)
