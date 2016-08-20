## setup raspberry pi

1. <http://www.andrewconnell.com/blog/setup-node-js-on-raspberry-pi-2-b>
    * download Raspbian Lite (<https://www.raspberrypi.org/downloads/raspbian/>)  
      using torrent (<https://addons.mozilla.org/de/firefox/addon/torrent-tornado/>)
    * unzip and copy to SD card using <https://sourceforge.net/projects/win32diskimager/>
2. <http://www.circuitbasics.com/raspberry-pi-basics-setup-without-monitor-keyboard-headless-mode/>
    * connect to raspberry using putty <http://www.heise.de/download/product/putty-7016>
    * get ip address of the raspberry from the router website DHCP leases list
    * default credentials: pi / raspberry
        >sudo raspi-config
3. install node
    1. `>sudo apt-get update`
    2.   `>sudo apt-get upgrade`
    3. `>wget http://node-arm.herokuapp.com/node_latest_armhf.deb`
    4.   `>sudo dpkg -i node_latest_armhf.deb`
    5.   `>node -v`

4. install mysql
   1. `>sudo apt-get install mysql-server -y` (<http://www.och-group.de/2015/08/21/installation-von-mysql-auf-debian-8-jessie/>)

5. install strongloop
   1. http://loopback.io/getting-started/
   2. `>sudo npm install -g strongloop`