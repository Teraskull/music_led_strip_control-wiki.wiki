![MLSC](https://user-images.githubusercontent.com/24798198/107574531-1d6d7300-6bef-11eb-8d7f-83c42a5784d2.png)  



This installation guide will help you to install your own MLSC on your Raspberry Pi.  
Check out the tutorial video I have created for the installation:  
[![Tutorial_Github](https://user-images.githubusercontent.com/7833146/106381265-d219c000-63b7-11eb-927d-43b96453d2d2.jpg)](https://youtu.be/ShpOVoOpqrQ)
## Overview

1. **[Install Server](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#1-install-server)**
    1. [Install MLSC](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#install-mlsc)
        1. [Automatic Setup Script](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#automatic-setup-script)
        2. [Manual Setup](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#manual-setup)
            1. Download and install dependencies
            2. Setup Microphone
            3. Install Music LED Strip Controller (MLSC)
    4. [Configure Music LED Strip Control](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#configure-music-led-strip-control)
    5. [Add MLSC to the autostart.](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#add-mlsc-to-the-autostart)
2. **[Install Client/Output](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#2-install-clientoutput)**
    1. [Local Raspberry Pi for Output](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#i-local-raspberry-pi-for-output)
    2. [ESP8266 Client](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#esp8266-client)

![Scheme_03](https://user-images.githubusercontent.com/24798198/107310140-209c1e00-6a8c-11eb-8bbb-0e99f63e667c.png)

***

# 1. Install Server
## Install MLSC

**Preconditions**  
I used a fresh installation of "Raspberry Pi OS Lite" 2021 11th January with the Kernel version 5.4. The hostname and password were changed and SSH was activated to connect it via Putty.  

You have two options for installing MLSC. You can use the automatic setup script or do a manual setup.

### Automatic Setup Script

Run the following command in your terminal:  
`curl -sSL https://raw.githubusercontent.com/TobKra96/music_led_strip_control/master/setup.sh | sudo bash`  

After the installation was successful, continue with the following steps: [Configure Music LED Strip Control](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#configure-music-led-strip-control)

### Manual Setup

#### Download and install dependencies

  
**Let's start**  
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
  

#### Setup microphone 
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
	
Now reboot.


#### Install Music LED Strip Controller (MLSC)
Move the the `/share` folder with:  
`cd /share`  
Clone the repository:  
`sudo git clone https://github.com/TobKra96/music_led_strip_control.git`  

## Configure Music LED Strip Control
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
Enter `http://<IP_OF_RASPBERRY_PI>:8080` replace <IP_OF_RASPBERRY_PI> with the IP or hostname of the raspberry pi.  
**Default Port: 8080**  
  
The Dashboard should appear. Select the General Settings in the navigation bar.  
![image](https://user-images.githubusercontent.com/7833146/104820976-e5198580-5838-11eb-96b4-1ae27904d872.png)  

Now you should see the General Settings with "Audio Source ID" and "Default Sample Rate".  
![image](https://user-images.githubusercontent.com/7833146/104821070-9e785b00-5839-11eb-91e6-b43eaa691400.png)  
Change it to the matching entry, we saw in the console output. "2 - default - 44100.0"  
--> Audio Source ID = 2 and Default Sample Rate = 44100  
Press save ![image](https://user-images.githubusercontent.com/7833146/104821139-278f9200-583a-11eb-8dcd-123805e5b44f.png) and the entries should be applied.  
![image](https://user-images.githubusercontent.com/7833146/104821178-5e65a800-583a-11eb-8cba-8ccbc2634dc0.png)  
Restart the program by pressing "CTRL+C" and restart it with `sudo python3 main.py`. The error should be dissapeard and the program selects the input device with the id 2.

## Add MLSC to the autostart.
You can easily create an autostart script for the program. Every time you start the raspberry pi, the program will run.
Stop MLSC if it still running.  

Create the autostart script:
`sudo nano /etc/init.d/mlsc`

Paste the following script and change the location of mlsc if neccessarry (/share/music_led_strip_control/server):

```
#! /bin/sh
### BEGIN INIT INFO
# Provides: mlsc
# Required-Start: $syslog
# Required-Stop: $syslog
# Default-Start: 2 3 4 5
# Default-Stop: 0 1 6
# Short-Description: Music LED Strip Control
# Description:
### END INIT INFO
 
case "$1" in
    start)
        echo "Start Music LED Strip Control"
		cd /share/music_led_strip_control/server
        sudo python3 main.py
        ;;
    stop)
        echo "MLSC will be stopped"
        # Stop program
        sudo killall python3
        ;;
    *)
        echo "User: /etc/init.d/mlsc {start|stop}"
        exit 1
        ;;
esac
 
exit 0
```

Change the rights of the script  
`sudo chmod 755 /etc/init.d/mlsc`  

Now you can test the script with:  
`sudo /etc/init.d/mlsc start`  
The server should start.  

You can stop the script with:  
`sudo /etc/init.d/mlsc stop`  

To add the script into the autostart enter:  
`sudo update-rc.d mlsc defaults`  

If you want to remove the script you can enter:  
`sudo update-rc.d -f mlsc remove`  


***
# 2. Install Client/Output
## i. Local Raspberry Pi for Output

![Scheme_03](https://user-images.githubusercontent.com/7833146/104821877-3a589580-583f-11eb-93a9-90d5ffd603d3.png)  
 
### Wiring
The LED Strip, the Power Supply for the LED Strip, and the Raspberry Pi have to share the same GND. This is important for the signal.
Connect all three ground connections together (Black wire in the scheme).
The signal data cable will be connected between the Raspberry PI and the LED Strip.
Use a resistor or potentiometer to reduce the Signal Ringing (see [Wikipedia Signal Ringing](https://en.wikipedia.org/wiki/Ringing_(signal))).
The value of the resistor depends on the cable quality and the signal cable length. It will be between 120 Ohm and 220 Ohm. I would recommend to use a potentiometer and adjust the resistance on the fly.

### Pinout Raspberry Pi 
Use the following Pinout on the Rasberry Pi:  
![Pinout_RaspberryPi](https://user-images.githubusercontent.com/7833146/105534645-15a46800-5cee-11eb-8904-82cc2ec8fd91.png)  
Pin 34: Ground Pin for the ground cable.  
Pin 12 (GPIO 18): Data Pin for the data cable.   

### Add output in MLSC
Start MLSC and open the web interface: `http://<IP_OF_RASPBERRY_PI>:8080` replace <IP_OF_RASPBERRY_PI> with the IP or hostname of the raspberry pi.  
**Default Port: 8080**    
Switch to the Device Settings:  
![image](https://user-images.githubusercontent.com/7833146/104822277-a76d2a80-5841-11eb-9a9f-4a854f3be5d1.png)  
Create a new device:  
![image](https://user-images.githubusercontent.com/7833146/104822297-c1a70880-5841-11eb-9e8e-76dc5bb1022f.png)  

Now enter the following changes:  
![image](https://user-images.githubusercontent.com/7833146/105535324-0bcf3480-5cef-11eb-912c-7d3123df02ae.png)  
1. Switch to the newly created device. It should appear as "Default Device".
2. Enter a name for the device.
3. Set the max FPS. More FPS cause higher CPU usage. I would recommend using 60 frames per second.
4. Enter the LED count.
5. Define the mid of the LED Strip. If you use your LED strip around a corner, you can enter the number of LEDs before the corner.
6. Select as "Used Output Type" "Output Raspberry Pi".
7. Adjust the brightness of the LEDs.
8. The GPIO Pin. Use GPIO 18.
9. Save the changes.

Now you can switch back to the Dashboard and select an effect. The LED strip should start to shine.

### Example with a WS2815 LED Strip
* Raspberry Pi 4
* WS2815 with 144 LED/m
* Power Supply with 12V 10A. Minimum needed current: 144 LEDs * 15mA = 2,16A --> 5A is the next common power supply with 12V.
* Potentiometer 0-2k Ohm
* TONOR Conference Microphone. You can use every Linux compatible USB Microphone or USB Soundcard with a connected microphone.

![RaspberryPiExample~2](https://user-images.githubusercontent.com/7833146/105534965-88adde80-5cee-11eb-980e-525cf88ca1da.jpg)  

## ESP8266 Client
Use an ESP8266 as a client. The Raspberry Pi will work as a server.  
![Scheme_04](https://user-images.githubusercontent.com/7833146/105535724-839d5f00-5cef-11eb-8af6-dafa4ee76826.png)

### Concept
For the Server and Client Architecture, we will create our own Wifi Access Point on the Raspberry Pi. This LED Wifi Network will be used for the LED Output data, which will be received by the ESP8266 clients. The Web Interface can be accessed by default Home Network via Ethernet (LAN Port with cable).  
![Scheme_05](https://user-images.githubusercontent.com/7833146/105537371-1fc86580-5cf2-11eb-9f50-824f7b4a2238.png)  

### Setup the Raspberry Pi
We start with the installation of the Accesspoint. It contains hostapd (the Access Point Software), dnsmasq (the DNS Server/Cache and DHCP Server) and dhcpcd (the DHCP Client).  

**Update the libraries:**  
`sudo apt-get update`  
`sudo apt-get upgrade`  

**Install the packages**  
`sudo apt install dnsmasq hostapd`  

**Configure the packages**  
We start with the dhcp settings.  
Open/create the following file:  
`sudo nano /etc/dhcpcd.conf`  
Paste the following content to the end of the file:  

	interface wlan0
	static ip_address=172.24.26.1/24

It should look like this:  
![image](https://user-images.githubusercontent.com/7833146/105538866-57381180-5cf4-11eb-9e84-1a9e9b11d274.png)  

In this file, we set the static IP address of the interface `wlan0`. You can choose your own static IP address.  
Confirm the changes with "Ctrl+X", "Y" and "Enter".  

Restart the DHCP Client Service:  
`sudo systemctl restart dhcpcd`  

We want to check if the wlan0 interface is available. Enter the following command:  
`ip l`  
You should see something like this:  
![image](https://user-images.githubusercontent.com/7833146/105539159-b564f480-5cf4-11eb-9360-b1b6616e0436.png)  

Now we continue with the DNS Server. Backup the current configuration:  
`sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.bak`  
Create a new config file:  
`sudo nano /etc/dnsmasq.conf`  
Enter the following lines:  

	# Activate the DHCP-Server for the Wifi-Interface
	interface=wlan0
	
	# DHCP-Server not active for Ethernet Network
	no-dhcp-interface=eth0
	
	# IPv4 Address Scope and Lease-Time
	dhcp-range=172.24.26.0,172.24.26.255,255.255.255.0,24h
	
	# DNS
	dhcp-option=option:dns-server,172.24.26.1

Change the IP address if needed. Ensure it matches with the static IP you set before.  
You can check the config with:  
`dnsmasq --test -C /etc/dnsmasq.conf`  
It should return "dnsmasq: syntax check OK."  
Restart DNSMASQ:  
`sudo systemctl restart dnsmasq`  
Show the status of dnsmasq:  
`sudo systemctl status dnsmasq`  
We will see something like this:  
![image](https://user-images.githubusercontent.com/7833146/105540538-a54e1480-5cf6-11eb-8f8d-65cfa689e451.png)  
It will be active and there should be no error.  

The service should start with the system start:  
`sudo systemctl enable dnsmasq`  

Now we can configure the access point software. Create a new config file:    
`sudo nano /etc/hostapd/hostapd.conf`  

Enter the following settings:  

	# Interface and driver
	interface=wlan0
	#driver=nl80211
	
	# Wifi Configuration
	ssid=MLSC-Wifi
	channel=1
	hw_mode=g
	ieee80211n=1
	ieee80211d=1
	country_code=DE
	wmm_enabled=1
	
	# Wifi Encryption
	auth_algs=1
	wpa=2
	wpa_key_mgmt=WPA-PSK
	rsn_pairwise=CCMP
	wpa_passphrase=wifipassword
	

**You have to change `country_code` with your own country code.**  
**Change the Wifi `channel` if the network performance is low.**  
**Change the password `wpa_passphrase`**  

Change the file rights. Only the admin should see the wifi password:  
`sudo chmod 600 /etc/hostapd/hostapd.conf`  
Check if the configuration worked:  
`sudo hostapd -dd /etc/hostapd/hostapd.conf`  
You can stop it with "Ctrl+C".  
If hostapd won't start, you can try to unblock the wifi with `sudo rfkill unblock all` and start hostapd again `sudo hostapd -dd /etc/hostapd/hostapd.conf`.  
Add hostapd to the autostart:  
`sudo nano /etc/default/hostapd`  
Add the following parameter:  

	RUN_DAEMON=yes
	DAEMON_CONF="/etc/hostapd/hostapd.conf"

Start hostapd and check the status:  
`sudo systemctl unmask hostapd`  
`sudo systemctl start hostapd`  
`sudo systemctl enable hostapd`  
`sudo systemctl status hostapd`  
The service should be active (running).  

If you are using the autostart of MLSC, we have to modify it. MLSC will start before the Access Point finished the initialization.
Open the autostart service:  
`sudo nano /etc/init.d/mlsc`  
Add `sleep 30s` between `cd /share/music_led_strip_control/server` and `sudo python3 main.py`. This will delay the start of MLSC. I know, it's not the most elegant solution, but it works. Increase/Decrease the waiting time of 30s if you see, MLSC will start before hostapd finished the initialization.
The autostart service should look like this:  
![image](https://user-images.githubusercontent.com/7833146/105545337-3a9fd780-5cfc-11eb-9f88-7af17fcd21ff.png)  
Restart the system and check if everything works.  

### Setup ESP8266
**Flash the firmware.**  
I am using the Ardiono IDE for flashing the software. Ensure you have installed the right board packages.
My Boardmanager URL is `https://dl.espressif.com/dl/package_esp32_index.json,http://arduino.esp8266.com/stable/package_esp8266com_index.json`. You can add this to the "Files/Preferences" Menu. Install the ESP Board Package inside the Board Manager and configure the Serial connections. This setting depends on your ESP Microcontroller you are using. In my case it's a NodeMCU with the following settings:  
![image](https://user-images.githubusercontent.com/7833146/105575719-eb928a80-5d6d-11eb-9dc2-efa745fb856f.png)

Now we have to install the needed libraries. Use the library manager for it:
`ESP8266WiFi`  
`WiFiUdp` 
`NeoPixelBus` (NeoPixelBus by Makuna)

Open the following file: `music_led_strip_control/client/udp/esp/nodemcu_client/nodemcu_client.ino`  
We have to modify the following variables:  
![image](https://user-images.githubusercontent.com/7833146/105575990-0f56d000-5d70-11eb-8923-368c42ead001.png)
1. `NUM_LEDS` Number of LEDs you are using.
2. `ssid` The Wifi SSID of your Access Point.
3. `password` The password of your Access Point.
4. `ip` The IP, that the ESP will use.
5. `gateway` The Gateway IP of your Raspberry Pi. This should be the static IP you set before.
6. `subnet` The Subnet Mask that your Access Point use.  

Now you can build the program and flash it to the ESP.  
![image](https://user-images.githubusercontent.com/7833146/105576125-fb5f9e00-5d70-11eb-9449-d4d17c12d71c.png)  
The LED of the ESP should blink during the Upload Process and the console of the Arduino IDE should show this:  
![image](https://user-images.githubusercontent.com/7833146/105576206-8345a800-5d71-11eb-8043-2620d718d9ae.png)  

Now we can start with the wiring. 
![Scheme_06](https://user-images.githubusercontent.com/7833146/105576468-382c9480-5d73-11eb-932e-32dabf0c6396.png)  
  
**Pinout**  
![Pinout_ESP](https://user-images.githubusercontent.com/7833146/105576402-d5d39400-5d72-11eb-9e73-72ce857bb6c9.png)  
Use a Ground Pin, to share the same Ground with LED Strip and Power supply.  
Use the GPIO 3 Pin (RX) for the Data Signal cable.  

### Setup MLSC
Start MLSC and open the web interface: `http://<IP_OF_RASPBERRY_PI>:8080` replace <IP_OF_RASPBERRY_PI> with the IP or hostname of the raspberry pi.  
**Default Port: 8080**  

Switch to the Device Settings:  
![image](https://user-images.githubusercontent.com/7833146/104822277-a76d2a80-5841-11eb-9a9f-4a854f3be5d1.png)  
Add a new device with the following Settings:  
![image](https://user-images.githubusercontent.com/7833146/105576646-88582680-5d74-11eb-9609-a539ba806a7b.png)  
1. Switch to the newly created device. It should appear as "Default Device".
2. Enter a name for the device.
3. Set the max FPS. More FPS cause higher CPU usage. I would recommend using 60 frames per second.
4. Enter the LED count.
5. Define the mid of the LED Strip. If you use your LED strip around a corner, you can enter the number of LEDs before the corner.
6. Select as "Used Output Type" "Output Network via UDP".
7. Set the IP Address of the ESP.
8. The port of the UDP connection. 7777 is the default setting.
9. Save the changes.  

Now you can turn on the LED Strip and check if the Network Connection and the LED strip works.

### Error Handling
There are multiple logging mechanisms implemented. The ESP Led Strip shows an LED Code during the connection phase.  
LED 1: Connecting - The LED Stip tries to connect. The LED will blink.  
LED 2: Reconnected - Indicates if the LED Strip reconnected to the Network.  
LED 3: WL_CONNECTED - ESP connected to the Wifi Network.  
LED 4: WL_NO_SHIELD - Could not find a wifi shield.  
LED 5: WL_IDLE_STATUS - The wifi is in the idle state.  
LED 6: WL_NO_SSID_AVAIL - Could not find the Wifi with the configured SSID.  
LED 7: WL_SCAN_COMPLETED - Network scan completed.  
LED 8: WL_CONNECTED - Connected to the Wifi.  
LED 9: WL_CONNECT_FAILED - The connection failed.  
LED 10: WL_CONNECTION_LOST - The connection to the wifi network was lost.  
LED 11: WL_DISCONNECTED - The ESP disconnected from the network.  

Additionally, you can monitor the serial output of the ESP. It will show you the current state.  
There is a hardware limitation of the maximum amount of clients that could connect to the raspberry pi.
On the Raspberry Pi 4 it's ~8 clients. The Raspberry Pi 3b+ supports ~20.
You can use a USB WiFi Dongle with the RT5370 Chipset to increase the limit to 100+.

## Example with a WS2812b LED Strip
Download the 3D Printer Files here:  
[Thingiverse Download](https://www.thingiverse.com/thing:4746518)

![Bild1](https://user-images.githubusercontent.com/7833146/105577428-e8050080-5d79-11eb-8c7f-5b96c8af3938.jpg)  
![Bild2](https://user-images.githubusercontent.com/7833146/105577429-e9cec400-5d79-11eb-9a12-dcee1c5d842b.jpg)  
![Bild3](https://user-images.githubusercontent.com/7833146/105577430-eb988780-5d79-11eb-8237-79fe2a5e1e2c.jpg)  
![Bild5](https://user-images.githubusercontent.com/7833146/105577596-f7387e00-5d7a-11eb-9d8e-a4971d8a5d54.jpg)  
![Bild9](https://user-images.githubusercontent.com/7833146/105577988-5c8d6e80-5d7d-11eb-89c1-358e1bf94436.jpg)
![Bild10](https://user-images.githubusercontent.com/7833146/105577989-5dbe9b80-5d7d-11eb-8f30-55d51903eb40.jpg)

Revision 1.0
