* Install raspbian lite
* Run raspi-config
* Set your hostname.
* Set gpu memory to 16MB
* Enable SSH if wanted
* Set locale/timezone
* Enable/set WiFi in raspi-config if needed.
* exit raspi-config
* sudo -i
* apt-get install git
* apt-get install samba samba-common-bin
* git clone http://github.com/spectrumero/spectranet.git
* cd tnfs/tnfsd
* make OS=LINUX
* copy tnfsd to /usr/local/sbin
* useradd -m tnfs
* mkdir -p /tnfs
* chown tnfs:tnfs /tnfs
* create /etc/systemd/system/tnfsd.service:
```
[Unit]
Description=TNFS Server
After=remote-fs.target
After=syslog.target

[Service]
User=tnfs
Group=tnfs
ExecStart=/usr/local/sbin/tnfsd /tnfs

[Install]
WantedBy=multi-user.target
```

* edit /etc/samba/smb.conf and add to bottom:
```
[tnfs]
        path = /tnfs
        writeable = Yes
        create mask = 0777
        directory mask = 0777
        public = yes
        force user = tnfs
        force group = tnfs
```
* systemctl daemon-reload
* systemctl enable tnfsd
* systemctl start tnfsd
* systemctl restart smbd
* verify that you can access the share on your tnfs from the desired hostname