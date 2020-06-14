Install Raspbian jessie Pixel

Configure WiFi

Enable SSH


Follow:
* [http://www.raspberryconnect.com/network/item/331-raspberry-pi-auto-wifi-hotspot-switch-no-internet-routing](http://www.raspberryconnect.com/network/item/331-raspberry-pi-auto-wifi-hotspot-switch-no-internet-routing)
* [http://isticktoit.net/?p=1383](http://isticktoit.net/?p=1383)
* [https://github.com/girst/hardpass-sendHID](https://github.com/girst/hardpass-sendHID)
* [http://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/](http://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/)
* [https://www.danpurdy.co.uk/web-development/raspberry-pi-kiosk-screen-tutorial/](https://www.danpurdy.co.uk/web-development/raspberry-pi-kiosk-screen-tutorial/)

`echo "dtoverlay=dwc2" | sudo tee -a /boot/config.txt`
`echo "dwc2" | sudo tee -a /etc/modules`

`sudo echo "libcomposite" | sudo tee -a /etc/modules`

`sudo touch /usr/bin/isticktoit_usb #create the file`

`sudo chmod +x /usr/bin/isticktoit_usb #make it executable`

`sudo nano /usr/bin/isticktoit_usb #edit the file`

`sudo nano /etc/rc.local`

`/usr/bin/isticktoit_usb # libcomposite configuration (insert before exit)`

`# Remove node v0.10.29`

`sudo apt-get remove nodejs nodejs-legacy`

`sudo apt-get remove npm   # if you installed npm`
