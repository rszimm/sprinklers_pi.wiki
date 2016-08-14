This page assumes you have a current running installation of sprinklers_pi. If not, follow the [[Installation]] instructions.

1. Stop your existing sprinklers_pi process:  
`sudo /etc/init.d/sprinklers_pi stop`
2. Backup your current settings:  
`cd /usr/local/etc`  
`sudo tar czf spinklers_pi.bak.tgz sprinklers_pi`
3. Download the latest source tarball:  
`wget https://github.com/rszimm/sprinklers_pi/archive/v1.0.9.tar.gz`
4. Unpack the source tarball:  
`tar -xzvf v1.0.9.tar.gz`
5. Build and install the module:
```Shell
cd sprinklers_pi-1.0.9
make -lwiringPi
sudo make install
```

You're done!  You can either reboot the raspberry pi or just run the following to start it without a reboot:  
`sudo /etc/init.d/sprinklers_pi start`