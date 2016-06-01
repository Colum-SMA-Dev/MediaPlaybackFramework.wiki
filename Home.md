Welcome to the MediaPlaybackFramework wiki!

[[Technology Stack]]

## Summary

	Media Frameworks is a cross platform, cross language open media authoring, logging and playback API that strives towards open standards and simplicity. 


Pilot Version Phase
	Lightweight approach, all browser based implementation. Create the simplest possible testable framework. Focus on images and simple transitions. Images will be tagged with XMP metadata this data will be parses into a MediaFrameworks scene file when it is uploaded.
	
Media Frameworks Language

*Scene : collection of media objects and authoring/playback parameters
*Parameter : Name value pair that the API understands
*Theme : collection of tags (tag set). Themes can use simplified Boolean logic to create sets of tags. We currently support AND, OR and ()
*Tag : keyword(s) for a media object


	
Requested Features
	
	Test group1 Digital City
		Zoned Random Images
		Video Subclips
		
	Test group2 SonicExperience
		FadeIn Fadeout audio
		Crossfade audio
		Audio Cues
			Consist of different sounds
		Audio SubClips
		
	
Phased Approach

Phase 1 Complete

	Strategy
	 
	Create the smallest possible API  to display basic media types with a simple client. The platform target for phase 1 will be a full HTML stack with an HTML client.
			Image : Stored in Azure
			Video: Played from Vimeo : uses vimeo tags and descriptions
			Audio: Played from SoundCloud : uses SC tags and descriptions
Phase 2
	Create other reference clients. WebGL, Python, C++ OpenGL or DierectX, Unity C#, MaxMSP Plugin, Epic Engine… Creating other clients will help us keep our API simple and flexible as we cross platforms and programming languages.
Phase 3
	
	Add features to API for more types of media with more specialized features/
		Audio/Video Sub clips
		3D objects 
		3D Markers and camera control
		Temporal Scene Editing
		Audio Parameters
			Cues

Architecture

Layers for Media Framework
· MediaPlayers : display media request responding to a MediaPlayerController or MediaHub 
	o HTMLCanvasMediaPlayer (priority 1)
	o HTMLWebGLMediaPlater (priority 2)
	o UnityGameEngineMediaPlayer (priority 3)
	o EpicGameEngineMediaPlayer (priority 3)
· MediaPlayerController : UI (staring with html) for building media scenes for playback on a hub or player
	o HTML interface
	o Saves MediaScene to JSON to local storage for testing or direct real-time control over a media Controller
	o Saves MediaScene to PlayerPlayerController
· MediaController : interacts with MediaHubs to control MediaPlayers by a MediaPlayerContoller of files using the MediaConrollerAPI
· MediaHub : Media Players subscribe to a media hub. MediaHub directly control players though a websocket
· MediaControllerAPI : API used to control MeidaPlayers and Hubs
· ServerPlayerController : Server that plays MediaScenes to MediaControllers

JSON

The proposed Scene specification was simplified and expanded to include some new feature both are included below for refernece

Proposed spec

{
  "version": "1",
  "name": "scene1",
  "scene": [
    {
      "mediaObject": {
        "name": "image",
        "type": "image",
        "mimeType": "image/png",
        "url": "http://someurl.com/image.png",
        "anmiationIn": "default",
        "anmiationOut": "default",
        "cachePolicy": "default",
        "tags": "some,tags"
      }
    },
    {
      "mediaObject": {
        "name": "video",
        "type": "video",
        "mimeType": "video/ogg",
        "url": "http://anotherurl.com/video.ogg",
        "anmiationIn": "default",
        "anmiationOut": "default",
        "cachePolicy": "default",
        "subclips": [
          {
            "in": "00:00:00:00",
            "out": "00:00:00:05",
            "tags": "some,tags"
          }
        ]
      }
    }
  ]
}



