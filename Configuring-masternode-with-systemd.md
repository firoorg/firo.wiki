Create a service file for firod:

`sudo nano /etc/systemd/system/firod.service`

Enter the following. Modify the `User`, `Group`, `PIDFile`, `ExecStart`, and `ExecStop` lines according to your own configuration:

```
[Unit]
Description=Firo daemon
After=network.target

[Service]
Type=forking
Restart=always
RestartSec=30

User=username
Group=username
PIDFile=/home/username/.firo/firod.pid

ExecStart=/usr/local/bin/firod
ExecStop=/usr/local/bin/firo-cli stop

[Install]
WantedBy=multi-user.target
```

Reload systemd:

`sudo systemctl daemon-reload`

Start firod with systemctl to test

`sudo systemctl start firod.service`

Then check if running with `./firo-cli getinfo`

To enable firod autostart at restart

`sudo systemctl enable firod.service`

To stop firod (e.g. to update)

`sudo systemctl stop firod.service`

You can restart firod with

`sudo systemctl restart firod.service`