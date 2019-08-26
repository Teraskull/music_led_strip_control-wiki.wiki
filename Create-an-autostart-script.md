You can easily create an autostart script for the programm. Every time you start the raspberry pi, the programm will run.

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
        echo "mlsc wird beendet"
        # Beende Programm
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