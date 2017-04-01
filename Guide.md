Seedbox installation

It has been tested with clean installs of:

* Ubuntu 12
* Ubuntu 13
* Ubuntu 14
* Ubuntu 15
* Ubuntu 16
* Debian 7
* Debian 8

Services that will be installed and configured are

1. vsftpd - ftp server
2. libtorrent/rtorrent
3. rutorrent
4. Nginx (webserver)
5. autodl-irssi
6. webmin (optional see section 3.7 below)

It takes about 10 minutes to run, depending on your server setup.

After you have run the script and everything is working, I suggest a reboot, the script does not automate this reboot, you need to do it manually using the reboot command.

####2. Main Script

Run the script from root, or if you have a sudo user already set up you can run it from there. If for some reason it is interrupted you can run it again to completion. Running the script multiple times will not cause any problems.

First download the script:
`wget --no-check-certificate https://raw.githubusercontent.com/arakasi72/rtinst/master/rtinst.sh`