# **STILL IN PROGRESS!!!! DO NOT USE!!!!**

![Scheme_01](https://user-images.githubusercontent.com/7833146/104626409-2aea1880-5696-11eb-925f-932f51b6d511.png)

This installation guide will help you to install your own MLSC on your Raspberry Pi.
## Overview

1. **Install Server**
    1. Download and install dependencies
    2. Setup Microphone
    3. Install Music LED Strip Controller (MLSC)
    4. Configure Music LED Strip Control
    5. Add MLSC to the autostart.
2. **Install Client/Output**
    1. Local Raspberry Pi for Output
    2. ESP8266 Client


***

# 1. Install Server
## i. Download and install dependencies
### Preconditions
I used a fresh installation of "Raspberry Pi OS Lite" 2021 11th January with the Kernel version 5.4. The hostname and password were changed and SSH was activated to connect it via Putty.
### Let's start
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
  

## ii. Setup microphone 
Please plug-in your microphone.    
Create/edit `/etc/asound.conf`  
`sudo nano /etc/asound.conf`  
Set the file to the following text  

	pcm.!default {
	    type hw
	    card 1
	}
	ctl.!default {
	    type hw
	    card 1
	}

You can save changes by pressing "Ctrl+X", "Y" and "Enter".  
Next, set the USB device to as the default device by editing  `/usr/share/alsa/alsa.conf`  
	
`sudo nano /usr/share/alsa/alsa.conf`
	

Enable the Default Card.  
Change  

	
	defaults.ctl.card 0
	defaults.pcm.card 0
	
To  

	
	defaults.ctl.card 1
	defaults.pcm.card 1
	  

Disable unused interfaces  
And Change:  

	
	#
	#  PCM interface
	#

	# redirect to load-on-demand extended pcm definitions
	pcm.cards cards.pcm
	
	pcm.default cards.pcm.default
	pcm.sysdefault cards.pcm.default
	pcm.front cards.pcm.front
	pcm.rear cards.pcm.rear
	pcm.center_lfe cards.pcm.center_lfe
	pcm.side cards.pcm.side
	pcm.surround21 cards.pcm.surround21
	pcm.surround40 cards.pcm.surround40
	pcm.surround41 cards.pcm.surround41
	pcm.surround50 cards.pcm.surround50
	pcm.surround51 cards.pcm.surround51
	pcm.surround71 cards.pcm.surround71
	pcm.iec958 cards.pcm.iec958
	pcm.spdif iec958
	pcm.hdmi cards.pcm.hdmi
	pcm.dmix cards.pcm.dmix
	pcm.dsnoop cards.pcm.dsnoop
	pcm.modem cards.pcm.modem
	pcm.phoneline cards.pcm.phoneline
	

To  

	
	#
	#  PCM interface
	#
	
	# redirect to load-on-demand extended pcm definitions
	pcm.cards cards.pcm
	
	pcm.default cards.pcm.default
	pcm.sysdefault cards.pcm.default
	#pcm.front cards.pcm.front
	#pcm.rear cards.pcm.rear
	#pcm.center_lfe cards.pcm.center_lfe
	#pcm.side cards.pcm.side
	#pcm.surround21 cards.pcm.surround21
	#pcm.surround40 cards.pcm.surround40
	#pcm.surround41 cards.pcm.surround41
	#pcm.surround50 cards.pcm.surround50
	#pcm.surround51 cards.pcm.surround51
	#pcm.surround71 cards.pcm.surround71
	#pcm.iec958 cards.pcm.iec958
	#pcm.spdif iec958
	#pcm.hdmi cards.pcm.hdmi
	#pcm.dmix cards.pcm.dmix
	#pcm.dsnoop cards.pcm.dsnoop
	#pcm.modem cards.pcm.modem
	#pcm.phoneline cards.pcm.phoneline
	



## iii. Install Music LED Strip Controller (MLSC)
Move the the `/share` folder with:  
`cd /share`  
Clone the repository:  
`sudo git clone https://github.com/TobKra96/music_led_strip_control.git`  

## iv. Configure Music LED Strip Control
All dependencies should be installed and the MLSC program was downloaded from git. Now we can execute the program and configure the main settings.
Navigate to the server folder with:  
`cd /share/music_led_strip_control/server`  
Start the program manually with:  
`sudo python3 main.py`  
You will get a terminal output like this:  
![image](https://user-images.githubusercontent.com/7833146/104820800-a46d3c80-5837-11eb-8ccd-8e851aeae65c.png)  

The error we saw is caused by the missing microphone config.  
We see:  

	Found the following audio sources:
	1 - USB PnP Audio Device: Audio (hw:1,0) - 44100.0
	2 - default - 44100.0
	********************************************************
	*                      Error                           *
	********************************************************
	Could not find the mic with the id: 0
	Use the first mic as fallback.
	Please change the id of the mic inside the config.
	Selected ID: 1
	Use 1 - USB PnP Audio Device: Audio (hw:1,0) - 44100.0
	Start open Audio stream

This console output means, it found two audio inputs with the ids 1 and 2. 1 is the USB Audio Device and 2 is the default audio device.  
We want to use "2 - default - 44100.0" as input device.  

Keep the program running and open a web-browser on a device in the same network.  
Enter `http://<IP_OF_RASPBERRY_PI>` replace <IP_OF_RASPBERRY_PI> with the IP or host name of the raspberry pi.  
The Dashboard should appear. Select the General Settings in the navigation bar.  
![image](https://user-images.githubusercontent.com/7833146/104820976-e5198580-5838-11eb-96b4-1ae27904d872.png)  

Now you should see the General Settings with "Audio Source ID" and "Default Sample Rate".  
![image](https://user-images.githubusercontent.com/7833146/104821070-9e785b00-5839-11eb-91e6-b43eaa691400.png)  
Change it to the matching entry, we saw in the console output. "2 - default - 44100.0"  
--> Audio Source ID = 2 and Default Sample Rate = 44100  
Press save ![image](https://user-images.githubusercontent.com/7833146/104821139-278f9200-583a-11eb-8dcd-123805e5b44f.png) and the entries should be applied.  
![image](https://user-images.githubusercontent.com/7833146/104821178-5e65a800-583a-11eb-8cba-8ccbc2634dc0.png)  
Restart the program by pressing "CTRL+C" and restart it with `sudo python3 main.py`. The error should be dissapeard and the program selects the input device with the id 2.
