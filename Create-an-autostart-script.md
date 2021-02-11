You can easily create an autostart script for the programm. Every time you start the raspberry pi, the programm will run.

## Add MLSC to the autostart.
You can easily create an autostart script for the program. Every time you start the raspberry pi, the program will run.
Stop MLSC if it still running.  

1. Create a file `mlsc.service` in `/etc/systemd/system/`:

```shell
sudo touch /etc/systemd/system/mlsc.service
```

2. Add this to the created file:

```ini
[Unit]
Description=Music LED Strip Control
After=network.target

[Service]
Type=simple
User=pi
WorkingDirectory=/share/music_led_strip_control/
ExecStart=sudo python3 server/main.py
Restart=always
RestartSec=5
KillMode=control-group

[Install]
WantedBy=multi-user.target
```

3. Next, run these commands to enable and start MLSC:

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

6. Done! Should restart on reboot.

To remove the service from autostart, run these commands:

```shell
sudo systemctl stop mlsc.service

sudo systemctl disable mlsc.service
```

**Note:** The `WorkingDirectory` specified here is in `/share`, so if you did not change anything during the installation, it should work without issues.