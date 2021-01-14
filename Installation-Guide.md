# **STILL IN PROGRESS**

![Scheme_01](https://user-images.githubusercontent.com/7833146/104626409-2aea1880-5696-11eb-925f-932f51b6d511.png)

This installation guide will help you to install your own MLSC on your Raspberry Pi.
## Overview



1. **Install Server**
    1. Download and install dependencies
    2. Setup Microphone
    3. Install Music LED Strip Control
    4. Configure Music LED Strip Control
    5. Add MLSC to the autostart.
2. **Install Client/Output**
    1. Local Raspberry Pi for Output
    2. ESP8266 Client


***

# 1. Install Server
## Download and install dependencies
### Preconditions
I used a fresh installation of "Raspberry Pi OS Lite" 2021 11th January with the Kernel version 5.4. The hostname and password were changed and SSH was activated to connect it via Putty.
1. **Update the libraries:**  
`sudo apt-get update`  
`sudo apt-get upgrade`  
2. **Install Audio Driver**  
`sudo apt-get install libatlas-base-dev`  
`sudo apt-get install portaudio19-dev` 
2. **Install python**   
`sudo apt-get install python3`
3. **Install all python libraries. I use pip for most packages:**  
`sudo apt-get install python3-pip` - Install Pip   
`pip3 install --upgrade pip` - Upgrade Pip to the newest version.  
`sudo pip3 install -I numpy==1.17.0` - Offers a lot of mathematic functions and matrix manipulation. We need this version because 1.16 has a memory leak by using queues.  
`sudo pip3 install cython` Needed to build rpi_ws281x.  
`sudo pip3 install scipy==1.3.0` Offers a gaussian filter.  
`sudo pip3 install flask` The webserver component.  
`sudo pip3 install pyaudio` - Offer the audio input stream, which will be processed.  
4. **Build and install ws281x library.**   
Search for the place you want to install the program. I will use the following location: `/share`. 
Navigate to the root dir with:  
`cd /`  
You can create a new folder with  
`sudo mkdir share`  
Navigate to your new location with  
`cd /share`  
If you have not yet installed git you can do so with the following command:  
`sudo apt-get install git`  
Install the dependencies for ws281x library:  
`sudo apt-get install build-essential python3-dev git scons swig`  
Ensure you are in the `/share` folder and clone the repository:  
`sudo git clone https://github.com/jgarff/rpi_ws281x.git`  
Move inside the cloned repository and build the project:  
`cd rpi_ws281x`  
`sudo scons` 
The Terminal output should look like this:  
![image](https://user-images.githubusercontent.com/7833146/104632436-faa67800-569d-11eb-81fb-a0b384c707a0.png)  
Now move inside the python folder and install the python package:  
`cd python`  
`sudo python3 setup.py install`  
6. Setup microphone  
	Create/edit `/etc/asound.conf`  
	`sudo nano /etc/asound.conf`  
	Set the file to the following text
	```
	pcm.!default {
	    type hw
	    card 1
	}
	ctl.!default {
	    type hw
	    card 1
	}
	```
	You can save changes by pressing "Ctrl+X", "Y" and "Enter".  
	Next, set the USB device to as the default device by editing  `/usr/share/alsa/alsa.conf`
	```
	sudo nano /usr/share/alsa/alsa.conf
	```

	Change

	```
	defaults.ctl.card 0
	defaults.pcm.card 0
	```
	To
	```
	defaults.ctl.card 1
	defaults.pcm.card 1
	```