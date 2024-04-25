## Pre-Setup
Excellent guide to "flashing" Access Point to get OpenWrt Installed and Configured: https://openwrt.org/toh/ubiquiti/unifiac#non-invasive_method_using_dd. - This is for the Unifi AP AC Pro.

This will cause the AP to no longer be on the Unifi Network Controller and not have an associated IP Address to the same network! - (This was prior to reconnecting it a few days later and having it be on the internal.leahycenter network again).
## Setup/Configuration
Connected Laptop using Ethernet, used spare Amazon Basic USB to Ethernet Adapter and connected the Laptop and Access Point Directly. Then had the Access point connected to the PoE Injector and set on the same LAN as the Laptop.

![image](https://github.com/seabar24/Capstone/assets/71162295/c4b8f732-5eda-4352-a263-d6940a4a69c5)

From there, I was able to connect to the OpenWrt page using http://192.168.1.1/cgi-bin/luci. The root credentials were root and a blank password, switched those once logged in and was able to configure to mess around with the Wifi Settings.
I reset up my Access Point by Going over to Network>Wireless. Removed a couple of the other OpenWrt Networks. And setup a new ESSID named Capstone Wifi with these configs:

![image](https://github.com/seabar24/Capstone/assets/71162295/a1f1c2d4-a37a-4ac6-98ad-5b0c22510411)

Network: lan being the lan connection for the Access Point. IMPORTANT SO DEVICES CAN ACTUALLY CONNECT TO THE ACCESS POINT!!!!!!

![image](https://github.com/seabar24/Capstone/assets/71162295/497df96b-65d2-41dc-b753-370674e3904d)

Save and then make sure to Save & Apply afterwards for changes to take effect!!!!

![image](https://github.com/seabar24/Capstone/assets/71162295/72a58a0f-91ea-4a73-8599-d82746c6a9e3)

![image](https://github.com/seabar24/Capstone/assets/71162295/4bb7eff6-2aee-494f-8989-ae27147cd4c4)

![image](https://github.com/seabar24/Capstone/assets/71162295/559ff29e-23be-402b-9dfa-d0987cbdc031)


## Features/Settings
### Overview Page
This shows a main overview of devices/networks configured on the OpenWrt Service.

This shows the main Network Device's CPU, Memory, and Storage Utilization.

![image](https://github.com/seabar24/Capstone/assets/71162295/8557bd39-de5d-4d7b-ad90-cda4ecf74157)

Next is the Networks and Active DHCP Leases. This is where the Networks that are configured Wired and DHCP Addresses are shown on the Network.

![image](https://github.com/seabar24/Capstone/assets/71162295/5407029e-619f-4a44-9333-27e7190ca0cd)

Wireless shows any active Wireless Networks/Connections being made.

![image](https://github.com/seabar24/Capstone/assets/71162295/70d7658d-841f-473b-9746-58038bf19357)

### Administration Page
This sets the router's password, SSH Access, and SSH Keys.
![image](https://github.com/seabar24/Capstone/assets/71162295/014c6e5e-a500-4bd7-9b0a-9f3648914ae4)

### Interface Page
This let's you configure different interfaces that the OpenWrt Server will detect. Similar to a virtual network controller/switch from VMWare. You can set different network addresses and where the Interfaces are coming/going.

![image](https://github.com/seabar24/Capstone/assets/71162295/bbfd69ea-3832-4ba5-8a14-e88d56ee8ccb)

### Wireless Page
This is the main page I used for configuring the APs on the OpenWrt server. This allowed for some interesting settings that I don't recall on the Unifi network controller such as randomly generating MAC Addresses, MAC Address Filtering, forcing network channel wavelengths, 802.11w customization, and defense against EAPOL-Key Reinstallation Attacks as an option. There was also a lot more options to Encryption methods compared to Unifi Network Controller.

![image](https://github.com/seabar24/Capstone/assets/71162295/41177053-05ff-4174-bd9d-45ac415ed795)

![image](https://github.com/seabar24/Capstone/assets/71162295/b0460f26-4132-4824-aa59-42ec713fa0ca)

![image](https://github.com/seabar24/Capstone/assets/71162295/d4d2d8b7-886a-42b5-8204-89d8d09f0966)

![image](https://github.com/seabar24/Capstone/assets/71162295/a69dba2b-c217-48d7-b23f-4b555843e5f5)

![image](https://github.com/seabar24/Capstone/assets/71162295/663db8f4-9e22-4ad4-b8f0-6024560aea89)


## Failings
The main failings I've had with OpenWrt is network/wireless configuration. I attempted to use OpenWrt on the Unifi UAP-LR I had with Wifi 4, but since the AP only had one Ethernet Port, this caused some issues. While I successfully installed OpenWrt on the device and could connect to it via the Laptop to manage it in the luci page, I couldn't actually connect out to the Internet when it was connected via Wifi. I tried remediating this by connect to the internal.leahycenter network via LAN on my Laptop, though it required a lot of setup/configuration and I was unsuccessful in getting it out to the Internet. Though I may come back to this sometime to fix it and get it out to the Internet for Wifi 4.

There is also the previously stated Wifi 6, which the chipset on the Unifi U6 Pro AP is not supported by OpenWrt. This meant that I had to find another way to Optimize the Wifi Connections. Though I was unsuccessful in finding a suitable Wifi Optimization software/OS in time.

## Compare/Contrast Unifi Network Controller & OpenWrt
### Compare
- They both have pretty similar settings with Wireless, Wired, Interface, VLANs, Routing, and other network configurations.
- Both have accessibility with backups/recovery in case something borks on a router/access point.

### Contrast
- Unifi is easier to use with the proprietary hardware given. While OpenWrt is a little more difficult to setup, though this may be due to my inexperience with OpenWrt.
- OpenWrt has more options/settings that is opened up compared to the Unifi Network Controller. (I.e Firewall settings, VLANs, Encryption Methods, Logging Server.)