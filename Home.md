Welcome to the MediaPlaybackFramework wiki!

## Summary

	Media Frameworks is a cross platform, cross language open media authoring, logging and playback API that strives towards open standards and simplicity. 

## Technology Stack

	Azure : used to host web services we are currently using node.js, 
		   document database we are currently using mongoDB to store scenes in JSON, 
		   blog storage raw storage for image files 
	Node.js packages
		Socket.io
		Many many more node packages I can list them all if you like…
	DataLayer 
		MongoDB holds scenes
	HTML
		Javascript 
			React https://facebook.github.io/react/
			Socket.io http://socket.io/
	WebAPIs
		Vimeo : video streaming
		SoundCloud : audio streaming
		MediaFrameworks Asset Store: image storage and parsing of XMP meta data to azure storage blob
			https://github.com/Colum-SMA-Dev/AssetStore
		MediaFrameworks Hub: manage websocket connections and loading scenes
			https://github.com/Colum-SMA-Dev/MediaHub
			https://github.com/Colum-SMA-Dev/MediaHubAPI
			https://github.com/Colum-SMA-Dev/MediaPlaybackFramework
			
		MediaFrameworks Controller: manage media frameworks scene
			https://github.com/Colum-SMA-Dev/html-controller

Diagram

Pilot Version Phase
	Lightweight approach, all browser based implementation. Create the simplest possible testable framework. Focus on images and simple transitions. Images will be tagged with XMP metadata this data will be parses into a MediaFrameworks scene file when it is uploaded.
	
		Scene : collection of media objects and authoring/playback parameters
		Parameter : Name value pair that the API understands
		Theme : collection of tags (tag set). Themes can use simplified Boolean logic to create sets of tags. We currently support AND, OR and ()
		Tag : keyword(s) for a media object
	
	JSON for Scene :
		Advantage : Simple syntax
		Disadvantage : Possible logical and parsing errors. Maybe need a lint checker
	Azure
		Advantage : Azure made it very easy to deploy and scale web services, blob storage and mongoDB
		Disadvantage :  Not free costing us about $100 a month to maintain
	Node.js 
		Advantage : 
		Disadvantage :
	Web Services
		Vimeo 
			Advantage : Open and can be free. Tags can be read without authorization.
			Disadvantage: Free version didn't support all of the player feature we wanted we ended up switching to a paid account. We also considered YouTube but YouTube requires authorization to read tags. The YouTube API also supports temporal tagging. When we started Vimeo API might have been better then YouTube but now I think YouTube may be better.
		SoundCloud:
			Advantage :  Lightweight and easy to use API
			Disadvantage : web and javascript only we will need to build proxy services for native playback outside of a browser
		AssetStore:
			Advantage :  Azure is fast, easy. Our service also translates XMP meta data into scene tags
			Disadvantage : No export back to XMP yet. No other web API outside of Azue. Might be nice to support flicker, instgarm or picasa…
	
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


Current Implementation Demo Scene

{
	"name": "GUIsceneSecurity",
	"version": "1",
	"maximumOnScreen": {
		"image": 3,
		"text": 1,
		"video": 1,
		"audio": 1
	},
	"displayDuration": 10,
	"displayInterval": 3,
	"transitionDuration": 1.4,
	"themes": {
			"MillBlower": "(formant 1khz AND formant 300hz) AND macro dur, (BP 300hz AND high freq amplified) AND macro dur, (HP 2khz AND BP 400hz) AND highpass beats, (BP 2khz AND BP 400hz AND BP 5khz) AND echo, (BP 400hz AND echo AND strong beat AND macro dur), (BP 1khz AND echo AND strong beat AND continuous)",
			"SnowPiercer": "highend clear AND (no beat AND timestretch)",
			"Squaredancing": "square wave, quantized",
	},
	"style": {
		"backgroundColor": "black"
	},
	"scene": [
		{
			"tags": "March, Soldiers, Guards, Beijing, China, Tienanmen Square, Forbidden City, Culture, Tradition, History, Underground, Walkway",
			"type": "video",
			"volume": 100,
			"url": "https://vimeo.com/126084982"
		},
		{
			"tags": "sculpture, Abraham Lincoln, Augustus Saint-Gaudens",
			"type": "image",
			"url": "https://smaassetstore.blob.core.windows.net/assetstoremattmacbook/404bfedf18ab6a71f11581f5791c374b/DN-080749.jpg"
		},
		{
			"tags": "hans solo",
			"solo": true,
			"type": "image",
			"url": "http://img1.wikia.nocookie.net/__cb20100129155042/starwars/images/0/01/Hansoloprofile.jpg"
		},
		{
			"tags": "demo video",
			"type": "video",
			"volume": 100,
			"url": "https://vimeo.com/1179590"
		},
		{
			"tags": "high freq attenuate, BP 300hz, natural sound foreground, periodic echo, complex source, no beat, wheels, squeak, El train, free field, processed source, short dur, formalizedScene",
			"type": "audio",
			"volume": 100,
			"url": "https://soundcloud.com/insound-3/elsstake09-altoechosegment-single"
		},
		{
			"tags": "high freq attenuate, BP 300hz, natural sound foreground, periodic echo, complex source, no beat, El train, wheels, squeak, free field, processed source, medium dur, formalizedScene",
			"type": "audio",
			"volume": 100,
			"url": "https://soundcloud.com/insound-3/elsstake09-altoechosegment"
		},
	]
}

