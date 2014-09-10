#### Q. What is the image/video size required to utilize the fullscreen?
By default we are using screen size of 1280x720. 
Upload images and videos of 1280x720 to take advantage of Full Screen.
You can use open source video converter [Handbrake](http://handbrake.fr/) to convert your videos.

#### Q. How Do I replace pisignage bootup brand video with my own?
Just upload your brand video in assets. The file name must be brand_intro.mp4. 
Recommended video size is 1280x720.

#### Q. Why is the TV auto on/off feature not working?
Check your HDMI cable for 1.4 compliance. Buy a High Speed HDMI cable of any make.
Belkin HDMI-M/M-2M-High Speed F3Y021bf2M (Black Gold) Data Cable works well in our setup.

#### Q. Why is the network not working?
If you are powering your device from TV USB port, the power may not be sufficient to drive ethernet interface.
Use separate power adopter and check your network settings.

#### Q. Why is my pi Not showing up on web interface through USB tethering?
Select ethernet in DHCP mode. Remove ethernet cable. Connect android phone and enable tethering and 3G/WIFI on your phone.
Traffic from pi should route through your phone now.

#### Q. How do I connect RPI with standalone PC?
connect PC ethernet port to Raspberry pi ethernet port using normal ethernet cable. No need of cross cable, since RPI Lan module is intelligent.

We have following IP alias on ethernet
iface eth0:1 inet static
	address 192.168.167.166
	netmask 255.255.255.0
	gateway 192.168.167.1
Configure your linux/windows network using GUI to following IP address; make sure you do not have wifi enabled.
address 192.168.167.167 netmask 255.255.255.0 gateway 192.168.167.1

Now you can ping 192.168.167.166 from your pc. or open your browser with http://192.168.167.166:8000/ to manage your pisignage.
