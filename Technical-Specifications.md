####Raspberry Pi based Digital Signage Player 
* Plays 720p (1280 × 720) HD video, JPG/PNG/GIF image formats, HTML files (no flash formats supported)  
* HDMI output with TV on/off and force HDMI source controls (optional RCA output available) 
* Power input from a standard USB power source (approx. 0.75A) 
* Software and Content stored in external SD card (class 10 device preferred, min 4GB)  
* Connectivity  
* USB cable connect to smartphones and laptops for configuration/upload of content (fixed IP address,USB tethering support needed in the mobile)  
* LAN connectivity either via Ethernet cable or (additional ) USB wi-fi adapter (DHCP based IP address)
 
####Player Software 
##### Asset Management 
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

####Settings 
* Set the name of the player for central management 
* TV settings adjustment for full screen utilisation
* Player configuration parameters 
* Software features enable control 

####Reports 
* Play Statistics  
* TV on/off/change channel log 
* Log messages for the events (Sync, Last seen by the server) 
* Upload details
* (Optional) Screenshots 

####Server Software 
#####Group  and Playlist Management 
* Create groups so that Players can be assigned to one of the groups 
* Multiple Players are associated to a group 
* Playlists are associated to a group 
* Depending on the Playlist all the players in the group are synced with the new content         

##### Admin Panel 
* Real-time status of TV, Player and content synchronisation 
* Reports and Logs for playlists 
* Central control of Player settings 

##### Customisation of Server Software to suit Enterprise needs 
* Server software is based on MEAN stack(node.js, mongodb, ExpressJS, AngularJS) 
* Socket.io(Websocket) based two-way communication between server and players 

***




