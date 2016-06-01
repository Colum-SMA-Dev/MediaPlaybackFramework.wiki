

The proposed Scene specification was simplified and expanded to include some new feature both are included below for refernece

Proposed spec

```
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
```