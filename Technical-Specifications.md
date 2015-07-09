##1.Specifications 
###A. Hardware Specifications
* (Pi 2 only)CPU - 900MHz quad-core ARM Cortex-A7 CPU with VideoCore IV 3D graphics core 
* (Pi 2 only)Memory - 1GB
* HDMI output with TV on/off and force HDMI source controls (optional RCA output available)
* Audio - Both on HDMI and 3.5mm Audio Jack
* Standard 5V USB power supply (min 0.75A, 2A recommended)
* Minimum 8GB Class 10 micro SD card(both Software and Content are stored here)
* Connectivity - Ethernet, Pi compatible USB Wifi adapter and USB tethering support
* IP Address - Default DHCP client, can be changed to Static Mode 

Refer to [Raspberry Pi site](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/) for more details 

###B. Supported Content Formats  
* Video - MP4/H.264 video full HD(1080p) or 720p format (server converts other formats to MP4/H.264 format)  
* Image - JPG/PNG/GIF, Images beyond zone resolution are made to fit maintaining aspect ratio
* HTML5 - upload single file with .html extension or full repository with .repo extension(index.html in root directory as the entry point)
* Google Calendar Support
* http Streams which are supported by [livestreamer for pi](http://docs.livestreamer.io/)
* rtsp Streams(for e.g. from IP camera)
* web links (with no flash content, heavy JavaScript sites may be sluggish due to CPU limitations) 
* Ticker for messages and RSS feed 

###C. Player Software
* OS - Built on top of standard Raspbian OS (configuration and few boot scripts modified during installation)
* Framework - node.js, server listening on port 8000
* Server real-time communications - Web-socket
* Display - webkit
* File Downloads - wget
* OS plus Software Size - Upto 3GB needed for OS
* Image size - 1.1GB Compressed
* Auto restart on crash, Software upgrade and License download from Server, Debug command console at server
* Previous Image fallback in case of Software upgrade failure
* File System Check and Repair on every boot
* Support for Boot time video play
* Network and Server configuration support with USB keyboard(F6 or Ctrl-n for setup, Ctrl-T for terminal)
* Software needs License file to run, otherwise a standard Ticker message is displayed
* Admin interface at <IP address>:8000 (default credentials pi & pi)
* Storing and uploading of hourly log of player activity, TV on and connectivity
* Event reporting to server and detailed debug log stored locally
* Overscan adjustment for TV
* Landscape and Portrait mode along with 1080p or 720p support for both Browser and Video
* CPU id based Registration and Monitoring

###D. Server Software
* Based on MEAN(mongodb, node.js, Express.js, AngularJS) stack
* Open Source server version is available at [git hub](https://github.com/ariemtech/pisignage-server)
* Hosted service is available at pisignage.com (free hosting upto 3 players)
* Register players using CPU id or auto detection in local server mode
* Arrange players in Groups for easy deployment
* Status panel to monitor current status, last reported, last synced, software update and other parameters
* Issue debug shell commands to individual player

####i. User Management(Available only with hosted service)
* Self signup with username selection which is also installation name
* One installation per user with free 3 player licenses
* Add collaborators (group-wise access is planned), Change password for content access, Delete players

####ii. Reports(Available only with hosted service) 
* Map-reduce of various stats to show at user level (player stats, connectivity, playlist stats)
* Drill down to individual player or items to access detailed stats 
* Log messages for the events
* Screenshots (planned feature) 
 
### Asset Management 
* Create assets by uploading files from smartphone or Browser 
* Create notices using provided HTML templates and images 
* Rename or delete the asset files 
* Auto sync from the server based on the playlist configuration 
* Disk space indication 

####Playlist Management 
* Default playlist for simple needs 
* Simple drag and rearrange for play order 
* Programmable duration for image/html files 
* Select the assets needed for the playlist 
* Auto indication of added and deleted assets in the playlist edit window 
* Simple start and stop operations along with optional TV on/off feature 
* Default playlist is played when there are no other playlists to play 
* Playlists have start and end dates (optional they can have time of the day limits also) 



#####Group  and Playlist Management 
* Create groups so that Players can be assigned to one of the groups 
* Multiple Players are associated to a group 
* Playlists are associated to a group 
* Depending on the Playlist all the players in the group are synced with the new content         


***



