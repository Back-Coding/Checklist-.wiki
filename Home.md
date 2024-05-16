#Remove LibreOffice
sudo apt-get remove --purge LibreOffice*  -y
sudo apt-get clean
sudo apt-get autoremove
#Remove MTP
sudo su
sudo apt remove libmtp-common libmtp-runtime libmtp9  -y
#Blocked USB Port
sudo apt-get remove --purge minitstick -y
sudo su
chmod 444/media
#Remove thunderbird
sudo apt-get remove --autoremove thunderbird -y
#Remove Evince document viewer
sudo apt-get remove --purge xreader -y
#Remove Docu-Scan
sudo apt-get remove --purge simple-scan -y
#Remove Image viewer
sudo apt purge xviewer -y
#Remove Test-Editor
sudo apt-get remove --purge xed -y
#Remove Screenshot
sudo apt-get remove gnome-screenshot -y
#Blocked printer command
sudo apt-get update -y
sudo apt remove cups -y
sudo apt-get remove --purge system-config-printer-udev -y
sudo apt-get remove --purge openprinting--ppds -y
sudo apt-get remove --purge ipp-used -y
sudo apt-get remove --purge foomatic-db-compressed-ppds -y
sudo apt-get remove --purge cups-browsed -y
sudo apt-get remove --purge cups-bad -y
sudo apt-get remove --purge cups-cups-client -y
sudo apt-get remove --purge cups-core-drivers -y
sudo apt-get remove --purge cups-core-daemon -y
sudo apt-get remove --purge cups-filters -y
sudo apt-get remove --purge cups-filters-core-drivers -y
sudo apt-get remove --purge cups-ipp-utils -y
sudo apt-get clean
sudo apt-get autoremove
#Remove warpinator Share file
sudo apt-get remove --purge warpinator -y
#Remove Bluetooth
sudo apt-get remove --purge blueman -y
#Remove Hexchat
sudo apt-get remove --purge hexchat -y
#Remove Transmission Bitorrent client
sudo apt-get --purge transmission-gtk -y
#Remove Drawing
sudo apt-get remove drawing -y
#Remove Sticky note
sudo apt-get remove --purge sticky -y
#Remove Game mode
sudo apt-get remove --purge gamemode -y
sudo apt-get remove --purge celluloid -y 
#Remove hypnotix
sudo apt-get remove --purge hypnotix -y
#Remove Doc-base
sudo apt-get remve --purge doc-base -y
#ping blocked
sudo apt-get remove iputils-ping -y
#Pix remove comd
sudo apt-get remove --purge pix -y
    
