# Intro
This device is hard to setup so in this section we describe what works in the field. I drew this up from what I have. It has been years ago i got this Waveshare finally to work (took some time!).

# Links
[official website of waveshare](https://www.waveshare.com/wiki/RS485_TO_POE_ETH_(B))

# Needed tools
On the website above you can find the VirCom tool. You need it.<br>
For convenience I posted the link here: [Vircom](https://files.waveshare.com/upload/4/42/VirCom_en.rar)<br>
If it does not work, go to the official website above.<br>

# Base instructions
See the official website first for more detailed information on the device.<br>

# Settings that have proven to work
Below settings are explained that work in the field. When you follow the steps you should be able to get the device working.<br>

## IP address 
The device per default is set to DHCP, meaning your router can assign an IP and you can find the device in your router page.<br>
Note down that IP address, you need it for Home Assistant.<br>

## Open webpage of device itself
The device has several ways to configure (parts of) it's settings.<br>
We start here. Enter the IP address you found above in a web browser. It should bring you to the page below.<br>
There you can enter a default password (it is strongly recommended your change this password in the settings page!!)<br>
The default password can be any at start (see official website).<br>

## First settings page
<img src="https://github.com/partach/ha_felicity/blob/main/pictures/waveshare_1.png" width="600" style="vertical-align: middle; margin: 0 10px;"/>
<br>
1: Your IP address by DHCP (If you want to change, set to static and choose your own within the subnet.<br>
2: Port number. This can be any port you like. Standard often used is 502 but can also be 9000 or whatever you like (HA needs this port number in the Felicity settings to communicate with the inverter)<br>
3: Work Mode: TCP Server<br>
4: Subnet mask: if DHCP is enabled leave as is.<br>
5: Gateway: your internet gateway address (if DHCP enabled leave as is). Else mostly the address of your router.<br>
6: Serial settings of the Modbus target: Baud rate is for TREX mostly 2400 baud and for IVGM mostly 9600. The others is 8,N,1,N (default for many applications).<br>
7: No-Data-Restart: Enable<br>
8: No Data Restart Time: Not sure if it matters much but 100 works.<br>
9: Reconnect time: I use 12 seconds, it works.<br>
10: Protocol: THIS MUST BE Modbus TCP To RTU.<br>
11: Instruction Time out: Not sure but 224 works.<br>
12: Enable multi-host: Yes (this is for the TCP part so that multiple clients can read the modbus data at the same time).<br>
<br><br>

## Vircom

<img src="https://github.com/partach/ha_felicity/blob/main/pictures/waveshare_3.png" width="600" style="vertical-align: middle; margin: 0 10px;"/>
<br>
You need to have Vircom installed (see above). Start Vircom_en.exe.<br>
It goes without saying the laptop of desktop you install Vircom on needs to be on the shame network.<br>
1: Select Device.<br>
2: In new window select Auto Search. This should find your device. If not, it is not seen on the network yet!<br>
3: When a device is found, chose edit device. This brings you to the next screenshot below. <br>
* The Green arrow in the picture shows transmit and receive figures of the modbus device. If the Waveshare AND the host modbus device are connected properly you should see these read and write counters rise.

## Vircom device settings
<img src="https://github.com/partach/ha_felicity/blob/main/pictures/waveshare_2.png" width="600" style="vertical-align: middle; margin: 0 10px;"/>
<br>
1: Network. This should be the same as you already filled-in in the default web page of the device itself.<br>
2: Serial: This also should be the same as you already filled-in in the default web page of the device itself.<br>
3: Advanced settings: DNS (assigned by router if DHCP), Transfer Protocol must be Modbus_TCP_Protocol.<br>
When finished changing the settings press button 'Modify Settings'.

## Vircom device advanced settings
<img src="https://github.com/partach/ha_felicity/blob/main/pictures/waveshare_4.png" width="600" style="vertical-align: middle; margin: 0 10px;"/>
<br>
1: Set to Auto query sotage type. Not sure if needed but this works.<br>
2: Enable RS485 Multi-host. Not sure if needed, but this works. <br>
3: Enable RS485 bus conflict detection.<br>
When finished changing the settings press first 'Ok' and then button 'Modify Settings' in the previous screen again.

This should hopefully do it.

