# Intro
This device is hard to setup so in this section we describe what works in the field.

# Links
[official website of waveshare](https://www.waveshare.com/wiki/RS485_TO_POE_ETH_(B))

# Needed tools
On the website above you can find VirCom. You need it.
For convenience i post the link here: [Vircom](https://files.waveshare.com/upload/4/42/VirCom_en.rar)
If it does not work, go to the official website above

# Base instructions
See the official website first for more detailed information on the device

# Settings that have proven to work
Below settings are explained that work in the field. When you follow the steps you should be able to get the device working.

## IP address 
The device per default is set to DHCP, meaning your router can assign an IP and you can find the device in your router page.
Note down that IP address, you need it for Home Assistant.

## Open webpage of device itself
The device has several way to configure (parts of) it's settings.
We start here. Enter the IP address you found above in a web browser. It should bring you to the page below.
There you can enter a default password (it is strongly recommended your change this password in the settings page!!)
Default password can be any at start (see official website).

## first settings page
<img src="https://github.com/partach/ha_felicity/blob/main/pictures/waveshare_1.png" width="600" style="vertical-align: middle; margin: 0 10px;"/>
1: Your IP address by DHCP (If you want to change set to static and chose your own within the subnet.
2: Port number. This can be any port you like. Standard often used is 502 but can also be 9000 or whatever you like (HA needs this port number in the Felicity settings to communicate with the inverter)
3: Work Mode: TCP Server
4: Subnet mask: if DHCP is enabled leave as is.
5: Gateway: your internet gateway address (if DHCP enabled leave as is). Else mostly the address of your router
6: Serial settings of the Modbus target: Baud rate is for TREX mostly 2400 baud and for IVGM mostly 9600. The others is 8,N,1,N (default for many applications)
7: No-Data-Restart: Enable
8: No Data Restart Time: Not sure if it matters much but 100 works
9: Reconnect time: I use 12 seconds, it works
10: Protocol: THIS MUST BE Modbus TCP To RTU
11: Instruction Time out: Not sure but 224 works
12: Enable multi-host: Yes (this is for the TCP part so that multiple clients can read the modbus data at the same time)

## Vircom
