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