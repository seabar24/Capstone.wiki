# De-authentication Hack of WPA 2

Here is a quick, silent tutorial of doing a Deauthentication Attack using the Kali Linux Tool [aircrack](https://www.kali.org/tools/aircrack-ng/):

[Deauthenticaion Attack](https://drive.google.com/file/d/1Ff_98pmGKkZ8y2ZYLbvsQN5I0U5tFbtv/view?usp=sharing)

### Pre-requisites
Make sure to have a [Wifi Adapter](https://www.amazon.com/dp/B0C3GY285L?psc=1&ref=ppx_yo2ov_dt_b_product_details) similar to this. This will be used to have two interfaces, one for monitoring and one for staying connected to the Network.

## Commands

- `airmon-ng check kill` - Will kill all the processes that may impede on aircrack doing it's job. (I.e NetworkManager, wpa_supplicant, and etc.)
- `airmon-ng start wlan0` - Will change the interface from `Managed` to `Monitor` mode so that the SSID to Client traffic is picked up and monitored.
- `airodump-ng wlan0` - Will start dumping the traffic on the `wlan0` interface.
   - `--band | -b <abg>` - Filters for the Network bandwidth. `a` being for 5 GHz. `b/g` being for 2.4 GHz.
   - `--channel | -c <#>` - Filters for the Network Channel to use.
   - `d` - Sets the Destination Address.
- `aireplay-ng` - Generates frames for use in different aircrack plays such as De-authentication
  - `0 <#>` - De-authentication Attack for a certain number of frames. Set #=0 to have it be recursive.
  - `a` - Sets the MAC Address of the SSID.

## Results of WPA2 Attack

![image](https://github.com/seabar24/Capstone/assets/71162295/90140511-b4ba-4ede-85cc-116701588bda)

This will keep on occurring while the Attack is persistent on WPA2. If the encryption is WPA3 or the Wifi has Protected Management Frames (PMF), the Attack will not succeed and the device will stay connected.

