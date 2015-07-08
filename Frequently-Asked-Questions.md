#[Outdated, please refer to website FAQ](http://pisignage.com/lp/faq)

********************************************************************************************************************


#### Q. What is the image/video size required to utilize the fullscreen?
By default we are using screen size of 1280x720. 
Upload images and videos of 1280x720 to take advantage of Full Screen.
If you are using pisignage.com cloud server to upload any format videos. The videos are converted in h264.mp4 format automatically. 
You can use open source video converter [Handbrake](http://handbrake.fr/) to convert your videos.

#### Q. How Do I replace pisignage bootup brand video with my own?
Just upload your brand video in assets. The file name must be brand_intro.mp4. 
Recommended video size is 1280x720.
#### Q. How do I get rid of "Powered by PiSignage" ticker?
Get in touch with us to buy one time license. 

#### Q. Why is the TV auto on/off feature not working?
Check your HDMI cable for 1.4 compliance. Buy a High Speed HDMI cable of any make.
Belkin HDMI-M/M-2M-High Speed F3Y021bf2M (Black Gold) Data Cable works well in our setup.

#### Q. Why is the network not working?
If you are powering your device from TV USB port, the power may not be sufficient to drive ethernet interface.
Use separate power adopter and check your network settings.

#### Q. Why is my pi Not showing up on web interface through USB tethering?
Select ethernet in DHCP mode. Remove ethernet cable. Connect android phone and enable tethering and 3G/WIFI on your phone.
Traffic from pi should route through your phone now.

#### Q. Why is my rebooting automatically once more on first install of piimage?
To reduce the image download size. The image is created using minimal disk size.
When it boots first time it resizes the partition to expand it use max capacity of sdcard.
After resize it reboots again.

#### Q. How do I connect RPI with standalone PC?
connect PC ethernet port to Raspberry pi ethernet port using normal ethernet cable. No need of cross cable, since RPI Lan module is intelligent.

Configure your linux/windows network using GUI to following IP address; make sure you do not have wifi enabled.
example: address 192.168.167.167 netmask 255.255.255.0 gateway 192.168.167.1

Connect USB keyboard to pi and press "F6" to configure network on Pi-Player. And open your browser url http://your-pi-address:8000/ to manage your PiSignage.
Alternatively you can use our [chrome app](https://chrome.google.com/webstore/detail/pisignage-discovery-remot/fngfhanhnojhlclbokgllbejdhnajedo) or [smartphone app](https://play.google.com/store/apps/details?id=com.ariemtech.pisignage)


#### Q. Can i connect my Wifi dongle to piSignage?
First connect ethernet and switch ON , Note down IP address displayed in Welcome screen , Open browser in your pc and enter IP address (ex:192.168.1.25:8000) in the address bar and press enter.
Browser will open pisignage user interface page , Select **settings**   the select **advanced settings**  and enter network name(**ssid**) and password and press **save and reboot** button

####Q. Is there any alternate software to burn image in Windows , Mac?
Yes , 
For Windows use  [Win32DiskImager](http://sourceforge.net/projects/win32diskimager/)
For Mac use [Apple pi Baker](http://sourceforge.net/projects/win32diskimager/)

####Q. Can i switch pisignage between 1080p and 720p ?
If pisignage version is greater than 1.0.4 , yes indeed you can.New released versions also support Portrait Mode.

####Q.Does your product come with any warranty?
 Please refer [Info](http://www.pisignage.com/lp/pricing.html)

####Q. What is Player ID?
It's a 16 digit number displayed in your welcome screen(ex : 0000-0000-7c45-9824) , Please note down this identifier in order to register your raspbery pi to our server.

####Q.How can i check network connection is established or NOT?
 Welcome screen will display network status. If network is down check network connection then reboot 
 Alternatively connect usb cable and ctrl+alt+t to open terminal and use linux tools ifconfig, ping etc to check connectivity.

####Q.If i have more than 20 raspbery pi boxes deployed around the my country can i control and check status about all those players?
Yes if you have registered all your players at  our server (http://www.pisignage.com/lp/index.html) Then you can upload/delete new content , you can check player status , playlist being played. ~~