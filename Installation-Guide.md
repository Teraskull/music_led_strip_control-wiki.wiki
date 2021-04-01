![MLSC](https://user-images.githubusercontent.com/24798198/107574531-1d6d7300-6bef-11eb-8d7f-83c42a5784d2.png)



This installation guide will help you install your own MLSC on your Raspberry Pi.

Check out the tutorial video I have created for the manual installation:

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

Installation was tested on a fresh image of "Raspberry Pi OS Lite" 2021 11th January with the Kernel version 5.4. The hostname and password were changed and SSH was activated to connect in headless mode.

There are two options for installing MLSC: Automatic Setup Script or Manual Setup.

## Automatic Setup Script

Run the following command in your terminal:
```shell
curl -sSL https://raw.githubusercontent.com/TobKra96/music_led_strip_control/master/setup.sh | sudo bash
```

After the installation was successful, continue with the following steps: [Configure Music LED Strip Control](https://github.com/TobKra96/music_led_strip_control/wiki/Installation-Guide/_edit#configure-music-led-strip-control)

## Manual Setup

**Note:** You do not need to do the Manual Setup if you already used the Automatic Setup Script.

### Download and install dependencies

1. **Update packages:**
```shell
sudo apt-get update
sudo apt-get upgrade
```

2. **Install Audio Driver**
```shell
sudo apt-get install libatlas-base-dev portaudio19-dev
```

2. **Install Python**
```shell
sudo apt-get install python3
```

3. **Install required Python modules:**

Install Pip:
```shell
sudo apt-get install python3-pip
```
Upgrade Pip to the newest version:
```shell
pip3 install --upgrade pip
```
Install Numpy (Offers a lot of mathematical functions and matrix manipulation. This version is required because 1.16 has a memory leak when using queues.):
```shell
sudo pip3 install -I numpy==1.17.0
```
Install Cython (Required to build the rpi_ws281x. module):
```shell
sudo pip3 install cython
```
Install Scipy (Offers a gaussian filter.):
```shell
sudo pip3 install scipy==1.3.0
```
Install Flask (The web server component.):
```shell
sudo pip3 install flask
```
Install PyAudio (Offers the audio input stream, which will be processed.):
```shell
sudo pip3 install pyaudio
```
Install coloredlogs:
```shell
sudo pip3 install coloredlogs
```
Install Flask_Login:
```shell
sudo pip3 install Flask_Login
```
Install Jinja2:
```shell
sudo pip3 install Jinja2
```
Install environs:
```shell
sudo pip3 install environs
```
Install waitress:
```shell
sudo pip3 install waitress
```


4. **Build and install the rpi_ws281x module.**

Select a place where you want to build the module. `/share` is used by default.

Create a new directory:
```shell
sudo mkdir /share
```
Navigate to the directory:
```shell
cd /share
```
Install Git:
```shell
sudo apt-get install git
```
Install the dependencies for rpi_ws281x module:
```shell
sudo apt-get install build-essential python3-dev scons swig
```
Ensure you are in the `/share` directory and clone the repository:
```shell
sudo git clone https://github.com/jgarff/rpi_ws281x.git
```
Move inside the cloned repository and build the project:
```shell
cd rpi_ws281x
sudo scons
```
The Terminal output should look like this:

![image](https://user-images.githubusercontent.com/24798198/107867139-6e43cc80-6e78-11eb-8ebe-ccc74bcecc77.png)

Move inside the `python` directory and install the python module:
```shell
cd python
sudo python3 setup.py install
```


### Setup microphone

Plug-in your USB microphone.

Create/edit `/etc/asound.conf` using Nano or any other preferred editor:
```shell
sudo nano /etc/asound.conf
```
Write the following text to `/etc/asound.conf`:
```shell
pcm.!default {
    type hw
    card 1
}
ctl.!default {
    type hw
    card 1
}
```
In Nano, you can save changes by pressing "Ctrl+X", "Y" and "Enter".

Set the USB device to be the default device by editing `/usr/share/alsa/alsa.conf`:
```shell
sudo nano /usr/share/alsa/alsa.conf
```

Enable the Default Card:

Change
```shell
defaults.ctl.card 0
defaults.pcm.card 0
```
To
```shell
defaults.ctl.card 1
defaults.pcm.card 1
```


Disable unused interfaces:

Change
```shell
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
```
To
```shell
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
```

Reboot:
```shell
sudo reboot
```


### Install Music LED Strip Controller (MLSC)
Navigate to the `/share` directory:
```shell
cd /share
```
Clone the repository:
```
sudo git clone https://github.com/TobKra96/music_led_strip_control.git
```


## Configure Music LED Strip Control
At this stage, MLSC and all dependencies should be installed. Now we can execute the program and configure the main settings.
Navigate to the server directory:
```shell
cd /share/music_led_strip_control/server
```
Run the program manually:
```shell
sudo python3 main.py
```
You will get a terminal output like this:

![image](https://user-images.githubusercontent.com/24798198/107866974-d0033700-6e76-11eb-8088-55da87ab9435.png)

The error in the screenshot is caused by the missing microphone config:

```log
Found the following audio sources:
1 - USB PnP Sound Device: Audio (hw:1,0) - 44100.0
2 - default - 44100.0
********************************************************
*                      Error                           *
********************************************************
Could not find the mic with the id: 0
Using the first mic as fallback.
Please change the id of the mic inside the config.
Selected ID: 1
Using 1 - USB PnP Sound Device: Audio (hw:1,0) - 44100.0
Leaving init_devices()
Starting Open Audio Stream...
```

The output means that MLSC found two audio inputs with the IDs 1 and 2. 1 is the USB Audio Device and 2 is the default audio device.
We want to use "2 - default - 44100.0" as the input device.

Keep the program running and open a web browser on a device on the same local network.

Enter the following into the search bar:
```
http://<IP_OF_RASPBERRY_PI>:8080
```

Replace `<IP_OF_RASPBERRY_PI>` with the IP or hostname of the Raspberry Pi.

Make sure the port is set to the default port: **8080**

The Dashboard should appear. Select the General Settings in the navigation bar:

![image](https://user-images.githubusercontent.com/7833146/104820976-e5198580-5838-11eb-96b4-1ae27904d872.png)

Now you should see the General Settings with "Audio Source ID" and "Default Sample Rate".

![image](https://user-images.githubusercontent.com/7833146/104821070-9e785b00-5839-11eb-91e6-b43eaa691400.png)

Change it to the matching entry that was in the console output, "2 - default - 44100.0":
```
Audio Source ID = 2
Default Sample Rate = 44100
```

![image](https://user-images.githubusercontent.com/7833146/104821178-5e65a800-583a-11eb-8cba-8ccbc2634dc0.png)

Press the "Save" button on the bottom of the General Settings page. The changes should be applied.

Restart MLSC:

Press "CTRL+C" and restart `main.py`:
```shell
sudo python3 main.py
```
The error should disappear and MLSC automatically will select the input device with the ID 2.

## Add MLSC to the autostart.
Using a `systemd` service, each time Raspberry Pi reboots, MLSC will run.

Stop MLSC if it still running.

1. Create a file `mlsc.service` in `/etc/systemd/system/`:
```shell
sudo touch /etc/systemd/system/mlsc.service
```

2. Add the following to the created `mlsc.service` file:
```ini
[Unit]
Description=Music LED Strip Control
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/share/music_led_strip_control/server
ExecStart=python3 main.py
Restart=always
RestartSec=5
KillMode=control-group

[Install]
WantedBy=multi-user.target

```

3. Run the following commands to enable and start MLSC:
```shell
sudo systemctl daemon-reload

sudo systemctl enable mlsc.service

sudo systemctl start mlsc.service
```

4. Reboot:
```shell
sudo reboot
```

5. Check if the service is running:
```shell
sudo systemctl status mlsc.service
```

MLSC should now restart on reboot.

To remove the service from autostart, run the following commands:

```shell
sudo systemctl stop mlsc.service

sudo systemctl disable mlsc.service
```

**Note:** The `WorkingDirectory` specified in the service is `/share`. If you did not change anything during the installation, the service should work without issues.

***
# 2. Install Client/Output
## i. Local Raspberry Pi for Output

![Scheme_03](https://user-images.githubusercontent.com/7833146/104821877-3a589580-583f-11eb-93a9-90d5ffd603d3.png)

### Wiring
The LED Strip, the Power Supply for the LED Strip, and the Raspberry Pi have to share the same GND. This is important for the signal.
Connect all three ground connections together (Black wire in the scheme).
The signal data cable will be connected between the Raspberry PI and the LED Strip.
Use a resistor or potentiometer to reduce the Signal Ringing (see [Wikipedia Signal Ringing](https://en.wikipedia.org/wiki/Ringing_(signal))).
The resistor value depends on the cable quality and the signal cable length. It can be between 120 Ohm and 220 Ohm.

I would recommend using a potentiometer and adjust the resistance directly.

### Raspberry Pi Pinout
Here is the pinout of the Raspberry Pi:

![Pinout_RaspberryPi](https://user-images.githubusercontent.com/24798198/107867579-53735700-6e7c-11eb-8fc9-2e746980004c.png)

Use any Ground Pin for the ground cable.

Pin 12 (GPIO 18): Data Pin for the data cable.

### Add output in MLSC
Start MLSC and open the web interface:
```
http://<IP_OF_RASPBERRY_PI>:8080
```

Replace `<IP_OF_RASPBERRY_PI>` with the IP or hostname of the Raspberry Pi.

Make sure the port is set to the default port: **8080**

Go to the Device Settings:

![image](https://user-images.githubusercontent.com/7833146/104822277-a76d2a80-5841-11eb-9a9f-4a854f3be5d1.png)

Create a new device:

![image](https://user-images.githubusercontent.com/7833146/104822297-c1a70880-5841-11eb-9e8e-76dc5bb1022f.png)

Now enter the following changes:

![image](https://user-images.githubusercontent.com/7833146/105535324-0bcf3480-5cef-11eb-912c-7d3123df02ae.png)

1. Switch to the previously created device. It should appear as "Default Device".
2. Enter a name for the device.
3. Set the max FPS. Higher FPS causes higher CPU usage. Using 60 FPS is recommended.
4. Enter the LED count.
5. Define the mid of the LED Strip. If you use your LED strip around a corner, you can enter the number of LEDs before the corner.
6. Select "Output Raspberry Pi" as "Used Output Type".
7. Adjust the brightness of the LEDs.
8. The GPIO Data Pin. Use GPIO 18.
9. Save the changes.

Now you can go back to the Dashboard and select an effect. The LED strip should turn on.

### Limitations
MLSC uses the [rpi_ws281x](https://github.com/jgarff/rpi_ws281x) library for the output signal.
We are using the PWM for signal generation.
If your LED strip only flicker or do not set the led colors as expected check your resistance of the potentiometer or resistor.
Another solution could be:

Since this library and the onboard Raspberry Pi audio
both use the PWM, they cannot be used together.  You will need to
blacklist the Broadcom audio kernel module by creating a file
`/etc/modprobe.d/snd-blacklist.conf` with

    blacklist snd_bcm2835

If the audio device is still loading after blacklisting, you may also
need to comment it out in the /etc/modules file.

On headless systems you may also need to force audio through hdmi
Edit config.txt and add:

    hdmi_force_hotplug=1
    hdmi_force_edid_audio=1

A reboot is required for this change to take effect

Some distributions use audio by default, even if nothing is being played.
If audio is needed, you can use a USB audio device instead.


### Example with a WS2815 LED Strip
* Raspberry Pi 4
* WS2815 144 LED/m 12V
* 12V 10A Power Supply. Minimum required current: 144 LEDs * 15mA = 2,16A --> 5A is the next common 12V power supply.
* Potentiometer 0-2k Ohm
* TONOR Conference Microphone. You can use any Linux compatible USB Microphone or USB Soundcard with a connected microphone.

![RaspberryPiExample~2](https://user-images.githubusercontent.com/7833146/105534965-88adde80-5cee-11eb-980e-525cf88ca1da.jpg)

## ESP8266 Client
Use an ESP8266 as a client. The Raspberry Pi will work as a server.

![Scheme_04](https://user-images.githubusercontent.com/7833146/105535724-839d5f00-5cef-11eb-8af6-dafa4ee76826.png)

### Concept
For the Server and Client Architecture, we will create our own WiFi Access Point on the Raspberry Pi. This LED Wifi Network will be used for the LED Output data, which will be received by the ESP8266 clients. The Web Interface can be accessed on the default Home Network via Ethernet (LAN Port with cable).

![Scheme_05](https://user-images.githubusercontent.com/7833146/105537371-1fc86580-5cf2-11eb-9f50-824f7b4a2238.png)

### Setup the Raspberry Pi
We start with the installation of the Access point. It contains hostapd (the Access Point Software), dnsmasq (the DNS Server/Cache and DHCP Server) and dhcpcd (the DHCP Client).

**Update packages:**
```shell
sudo apt-get update
sudo apt-get upgrade
```

**Install required packages:**
```shell
sudo apt install dnsmasq hostapd
```

**Configure the packages:**

If your wifi is already configured with a network, please delete the network config:
* In the terminal type: sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
* Delete the relevant wifi network block (including the ‘network=’ and opening/closing braces.
* Press ctrl-x followed by ‘y’ and enter to save the file.
* You’re done!

We start with the DHCP settings.

Open/create the following file:
```shell
sudo nano /etc/dhcpcd.conf
```

Paste the following content to the end of the file:
```ini
interface wlan0
static ip_address=172.24.26.1/24
```

You can choose your own static IP address.

It should look like this:

![image](https://user-images.githubusercontent.com/7833146/105538866-57381180-5cf4-11eb-9e84-1a9e9b11d274.png)

In this file, we set the static IP address of the interface `wlan0`.

In Nano, you can save changes by pressing "Ctrl+X", "Y" and "Enter".

Restart the DHCP Client Service:
```shell
sudo systemctl restart dhcpcd
```

We want to check if the wlan0 interface is available. Enter the following command:
```shell
ip l
```

You should see something like this:

![image](https://user-images.githubusercontent.com/7833146/105539159-b564f480-5cf4-11eb-9360-b1b6616e0436.png)

Now we continue with the DNS Server. Backup the current configuration:
```shell
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.bak
```

Create a new config file:
```shell
sudo nano /etc/dnsmasq.conf
```

Enter the following lines:
```ini
# Activate the DHCP-Server for the Wifi-Interface
interface=wlan0

# DHCP-Server not active for Ethernet Network
no-dhcp-interface=eth0

# IPv4 Address Scope and Lease-Time
dhcp-range=172.24.26.0,172.24.26.255,255.255.255.0,24h

# DNS
dhcp-option=option:dns-server,172.24.26.1
```

Change the IP address if needed. Ensure it matches with the static IP you set before.

You can check the config with:
```shell
dnsmasq --test -C /etc/dnsmasq.conf
```

It should return "`dnsmasq: syntax check OK.`"

Restart DNSMASQ:
```shell
sudo systemctl restart dnsmasq
```

Show the status of dnsmasq:
```shell
sudo systemctl status dnsmasq
```

We will see something like this:

![image](https://user-images.githubusercontent.com/7833146/105540538-a54e1480-5cf6-11eb-8f8d-65cfa689e451.png)

It will be active and there should be no errors.

Enable the service to start on reboot:
```shell
sudo systemctl enable dnsmasq
```

Now we can configure the access point software.

Create a new config file:
```shell
sudo nano /etc/hostapd/hostapd.conf
```

Enter the following settings:
```ini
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
```

**You have to change `country_code` with your own country code.**

**Change the Wifi `channel` if the network performance is low.**

**Change the password in `wpa_passphrase`**

Change the file rights. Only the admin should see the wifi password:
```shell
sudo chmod 600 /etc/hostapd/hostapd.conf
```

Check if the configuration worked:
```shell
sudo hostapd -dd /etc/hostapd/hostapd.conf
```

You can stop it with "Ctrl+C".

If hostapd won't start, you can try to unblock the WiFi and start hostapd again:
```shell
sudo rfkill unblock all
sudo hostapd -dd /etc/hostapd/hostapd.conf
```

Add hostapd to the autostart:
```shell
sudo nano /etc/default/hostapd
```

Add the following parameters:
```ini
RUN_DAEMON=yes
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

Start hostapd and check the status:
```shell
sudo systemctl unmask hostapd
sudo systemctl start hostapd
sudo systemctl enable hostapd
sudo systemctl status hostapd
```

The service should be active (running).

Restart the system and check if everything works:
```shell
sudo reboot
```

### Setup ESP8266
**Flash the firmware.**

Arduino IDE was used for flashing the firmware. Ensure you have installed the right board packages.

My Boardmanager URL is:
```
https://dl.espressif.com/dl/package_esp32_index.json,http://arduino.esp8266.com/stable/package_esp8266com_index.json
```
You can add this to the "Files/Preferences" Menu. Install the ESP Board Package inside the Board Manager and configure the Serial connections. This setting depends on your ESP Microcontroller you are using.

In my case it's a NodeMCU with the following settings:

![image](https://user-images.githubusercontent.com/7833146/105575719-eb928a80-5d6d-11eb-9dc2-efa745fb856f.png)

Now we have to install the required libraries. Use the library manager for it:
```
ESP8266WiFi
WiFiUdp
NeoPixelBus
```
(NeoPixelBus by Makuna)

Open the following file:
```
music_led_strip_control/client/udp/esp/nodemcu_client/nodemcu_client.ino
```

Modify the following variables:

![image](https://user-images.githubusercontent.com/7833146/105575990-0f56d000-5d70-11eb-8923-368c42ead001.png)

1. `NUM_LEDS` Number of LEDs you are using.
2. `ssid` The Wifi SSID of your Access Point.
3. `password` The password of your Access Point.
4. `ip` The IP, that the ESP will use.
5. `gateway` The Gateway IP of your Raspberry Pi. This should be the static IP you set before.
6. `subnet` The Subnet Mask that your Access Point uses.

Now you can build the program and flash it to the ESP:

![image](https://user-images.githubusercontent.com/7833146/105576125-fb5f9e00-5d70-11eb-9449-d4d17c12d71c.png)

The LED of the ESP should blink during the Upload Process and the console of the Arduino IDE should show this:

![image](https://user-images.githubusercontent.com/7833146/105576206-8345a800-5d71-11eb-8043-2620d718d9ae.png)

Now we can start with the wiring:

![Scheme_06](https://user-images.githubusercontent.com/7833146/105576468-382c9480-5d73-11eb-932e-32dabf0c6396.png)

**Pinout**

![Pinout_ESP](https://user-images.githubusercontent.com/7833146/105576402-d5d39400-5d72-11eb-9e73-72ce857bb6c9.png)

Use a Ground Pin to share the same Ground with LED Strip and Power supply.

Use the GPIO 3 Pin (RX) for the Data Signal cable.

### Setup MLSC
Start MLSC and open the web interface:
```
http://<IP_OF_RASPBERRY_PI>:8080
```

Replace `<IP_OF_RASPBERRY_PI>` with the IP or hostname of the Raspberry Pi.

Make sure the port is set to the default port: **8080**

Go to the Device Settings:

![image](https://user-images.githubusercontent.com/7833146/104822277-a76d2a80-5841-11eb-9a9f-4a854f3be5d1.png)

Add a new device with the following Settings:

![image](https://user-images.githubusercontent.com/7833146/105576646-88582680-5d74-11eb-9609-a539ba806a7b.png)

1. Switch to the newly created device. It should appear as "Default Device".
2. Enter a name for the device.
3. Set the max FPS. Higher FPS causes higher CPU usage. Using 60 FPS is recommended.
4. Enter the LED count.
5. Define the mid of the LED Strip. If you use your LED strip around a corner, you can enter the number of LEDs before the corner.
6. Select "Output Network via UDP" as "Used Output Type".
7. Set the IP Address of the ESP.
8. The port of the UDP connection. 7777 is the default setting.
9. Save the changes.

Now you can turn on the LED Strip and check if the Network Connection and the LED strip works.

### Error Handling
There are multiple logging mechanisms implemented. The ESP Led Strip shows an LED Code during the connection phase.  
LED 1: Connecting - The LED Stip tries to connect. The LED will blink.  
LED 2: Reconnected - Indicates if the LED Strip reconnected to the local network.  
LED 3: WL_CONNECTED - ESP connected to the WiFi Network.  
LED 4: WL_NO_SHIELD - Could not find a WiFi shield.  
LED 5: WL_IDLE_STATUS - The WiFi is in the idle state.  
LED 6: WL_NO_SSID_AVAIL - Could not find the Wifi with the configured SSID.  
LED 7: WL_SCAN_COMPLETED - Network scan completed.   
LED 8: WL_CONNECTED - Connected to the WiFi.  
LED 9: WL_CONNECT_FAILED - The connection failed.  
LED 10: WL_CONNECTION_LOST - The connection to the WiFi network was lost.  
LED 11: WL_DISCONNECTED - The ESP disconnected from the local network.  
  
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

Revision 2.2
