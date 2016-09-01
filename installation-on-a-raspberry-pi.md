## setup raspberry pi "jessie"

1. <http://www.andrewconnell.com/blog/setup-node-js-on-raspberry-pi-2-b>
    * download Raspbian Lite (<https://www.raspberrypi.org/downloads/raspbian/>)  
      using torrent (<https://addons.mozilla.org/de/firefox/addon/torrent-tornado/>)
    * unzip and copy to SD card using <https://sourceforge.net/projects/win32diskimager/>
2. <http://www.circuitbasics.com/raspberry-pi-basics-setup-without-monitor-keyboard-headless-mode/>
    * connect to raspberry using putty <http://www.heise.de/download/product/putty-7016>
    * get ip address of the raspberry from the router website DHCP leases list
    * default credentials: pi / raspberry
        >sudo raspi-config
3. install node - old version - do not execute
    1. `>sudo apt-get update`
    2.   `>sudo apt-get upgrade`
    3. `>wget http://node-arm.herokuapp.com/node_latest_armhf.deb`
    4.   `>sudo dpkg -i node_latest_armhf.deb`
    5.   `>node -v`
    6.   `sudo dpkg -r node`

4. install node
    1. http://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/
    1. `>curl -sL https://deb.nodesource.com/setup_6.x > node_setup_6.x`
    2. `>chmod u+x node_setup_6.x`
    3. `>sudo ./node_setup_6.x`
        * The previous command updates our package repository to include the NodeSource packages.  Now, let’s install Node.js!
    4. `>sudo apt-get install -y nodejs`
    5. `>node -v`

4. install mysql
   1. `>sudo apt-get install mysql-server -y` (<http://www.och-group.de/2015/08/21/installation-von-mysql-auf-debian-8-jessie/>)

4. install mongodb <http://yannickloriot.com/2016/04/install-mongodb-and-node-js-on-a-raspberry-pi/>
   1. `>sudo apt-get update`
   2. `>sudo apt-get upgrade`
   3. `>sudo apt-get install mongodb-server`
   4. `>mongo`

5. install strongloop
   1. http://loopback.io/getting-started/
   3. `>sudo chown -R $USER /usr/local` (enable install strongloop without sudo)
   4. `>sudo chown -R $USER /usr/lib/node_modules` (<https://github.com/strongloop/strongloop/issues/177>)
   5. `>sudo npm install -g strongloop`   (to uninstall again `>sudo npm uninstall -g strongloop`)

6. troubleshooting node
   * <https://github.com/npm/npm/wiki/Troubleshooting>
   * `>npm cache clean`
   
7. install strongloop production environment
   1. `>sudo npm install -g strong-pm@5.1.0 --unsafe-perm`
   2. `>sudo sl-pm-install --systemd`
   3. start the service `> sudo systemctl start strong-pm`
   3. test the service is running `> sudo systemctl status strong-pm -l`