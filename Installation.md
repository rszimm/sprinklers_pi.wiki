Installation of the Sprinklers Pi software on the Raspberry Pi is very simple.  Start with these steps:

1. Start with a generally clean instance of Raspberry Pi Raspbian installation.  If you have software already installed, please note that the Sprinklers Pi software defaults binding to port 8080 on startup, so make sure that port is clear.
2. You will need the WiringPi module.  Details are here: <http://wiringpi.com/download-and-install/>
3. Install the sqlite3 library (technically this step is optional, but why not do it anyway?) and the appropriate build tools:  
`sudo apt-get install libsqlite3-dev build-essential`
4. Download the latest source tarball:  
`wget http://stuff.intelligent-isi.com/sprinklers_pi/sprinklers_pi-1.0.4.tar.gz`
5. Unpack the source tarball:  
`tar -xzvf sprinklers_pi-1.0.4.tar.gz`
6. Build and install the module:  
`cd sprinklers_pi-1.0.4
make
sudo make install`

You're done!  You can either reboot the raspberry pi or just run the following to start it without a reboot:  
`sudo /etc/init.d/sprinklers_pi start`

Proceed to [Configuration][Configuration] to aid you in configuring your Sprinklers Pi software