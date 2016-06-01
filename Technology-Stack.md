## Technology Stack

* Azure : used to host web services we are currently using node.js, 
		   document database we are currently using mongoDB to store scenes in JSON, 
		   blog storage raw storage for image files 
*Node.js packages
		Socket.io
		Many many more node packages I can list them all if you like…
*DataLayer 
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