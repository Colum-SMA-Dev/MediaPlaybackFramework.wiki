Welcome to the MediaPlaybackFramework wiki!

[[Technology Stack]]

## Summary
>Media Frameworks is a cross platform, cross language open media authoring, logging and playback API that strives towards open standards and simplicity. 


Pilot Version Phase
>Lightweight approach, all browser based implementation. Create the simplest possible testable framework. Focus on images and simple transitions. Images will be tagged with XMP metadata this data will be parses into a MediaFrameworks scene file when it is uploaded.
	
Media Frameworks Language

*Scene : collection of media objects and authoring/playback parameters
*Parameter : Name value pair that the API understands
*Theme : collection of tags (tag set). Themes can use simplified Boolean logic to create sets of tags. We currently support AND, OR and ()
*Tag : keyword(s) for a media object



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



