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
### Administration Page


## Failings

## Compare/Contrast Unifi Network Controller & OpenWrt
### Compare
- They both have pretty similar settings with Wireless, Wired, Interface, VLANs, Routing, and other network configurations.
- Both have accessibility with backups/recovery in case something borks on a router/access point.

### Contrast
- Unifi is easier to use with the proprietary hardware given. While OpenWrt is a little more difficult to setup, though this may be due to my inexperience with OpenWrt.
- OpenWrt has more options/settings that is opened up compared to the Unifi Network Controller. (I.e Firewall settings, VLANs, Encryption Methods, Logging Server.)