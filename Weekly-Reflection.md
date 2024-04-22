# Sprint 1
> A weekly reflection for capstone that covers:

> - Summary of accomplishments, tasks worked on, tasks completed

> - Issues encountered and how you addressed them

> - Skills acquired or strengthened and lessons learned

> - Thoughts/ideas that may impact the next week of work on your Capstone

## Week 2
Summary: This week's tasks that got completed were: meeting with Joe Eastman and purchasing the hardware. Once the hardware is in, the project can get into motion. The meeting with Joe consisted of catching up about the project and where to go from here. Joe suggested this sprint to have the hardware in and setup for the demo in week 3; as well as "prettying up" the Github page with other automated tasks for the next couple of sprints.

Issues: N/A

Skills Acquired: N/A

Thoughts for Next Week: Go into next week and get setup with the hardware.

## Week 3
Summary: Hardware has been shipped and brought over to the IoT labs to get it setup. There's a Ubiquiti server setup on my laptop for running the different AP's through the Internal Leahy Network.

Issues: One issue that arose while setting up the hardware was the Wifi 6 AP not "adopting" to the network on my laptop. It seemed the AP was managed on another network at some point and hasn't been factory reset. When I tried factory resetting it, it still was having the issue. I unfortunately didn't have as much time to fix this issue, and will try to resolve it for next week. 

Skills Acquired: Setting up and configuring Ubiquiti Access Points to run with the Internal Leahy Network.

Thoughts for Next Week: Gotta go in and fix some issues with the second Access Point, will also have to see about getting a third one. But if the Wifi 6 AP doesn't work, there may be other problems to come with having other Access Points.

## Week 4
Summary: As stated in last weeks reflection, I had some issues with the Wifi 6 Access Point not "adopting" to the Ubiquiti server I had set up. I was not able to resolve this issue and may need further help in this matter. On the bright side, I was able to setup the Wifi 5 Access Point perfectly and was able to connect my iPhone via the Wifi Settings. 

Issues: The issue seems to be something with it being a part of a previous network. I've exhausted the ways the Ubiquiti guides have explained to fix this issue. Physically trying to factory reset it still has the issue of not being able to adopt. Trying to SSH into it with root, my credentials, and ubnt (which was one guides answer for SSH Access) did not yield anything. During my research, I saw that this was a common issue with U6-Pros and trying to adopt them. It may have something to do with an ACL or certain port that is closed. If this is the case, I would need to ask for access from the networking team to help with this as that would be out of my control. 

Skills Acquired: Creating Wifi network from Ubiquiti AP

Thoughts for Next Week: Will have to ask Joe Eastman his thoughts on this as well as possibly get the Leahy Center team to help me out with this. Will keep looking further into other solutions for this.

# Sprint 2
> A weekly reflection for capstone that covers:

> - Summary of accomplishments, tasks worked on, tasks completed

> - Issues encountered and how you addressed them

> - Skills acquired or strengthened and lessons learned

> - Thoughts/ideas that may impact the next week of work on your Capstone

## Week 5

Summary: Wifi 6 (U6-Pro) AP was able to adopt successfully. Trying to troubleshoot into issues of why it was not adopting and making sure that the connections to the AP are actually Wifi 6 and not rolling back to Wifi 5. 

Issues: Making sure that my AP stayed adopted and that the frequency given was actually 802.11ax and not rolled back.

Skills Acquired: N/A

Thoughts for Next Week: Understanding the difference between the different connections of Wifi 5 and 6. Making sure each AP is consistently giving the correct frequency. 

## Week 6

Summary: Confirmed that the Wifi 6 AP is giving off the correct frequency (can confirm from settings when connected to 802.11ax and 802.11ac). Also downloaded the tool `iperf` for documenting download/upload speeds when connected to the different versions. Began baseline for devices connected to different versions of Wifi and different connections to AP (i.e. when One device or multiple devices are connected).

Issues: Had some issues between the two devices I used for the test (my iPhone and my laptop connection) with sometimes connection iPhone completely stopping and turning Poor within Unifi Network Controller.

Skills Acquired: Learned iperf commands for running a server and client connections. 

Thoughts for Next Week: Gonna try to see if I can get Wifi 5 speed tests as well as finish 2 devices connected for baseline of Wifi 6.

## Week 7

Summary: Completed baseline tests for Wifi 6 and Wifi 5  when connected to only iPhone, Laptop, and when connected to both. Resolved some pre-existing issues with 802.11ax not giving correct frequency to devices connected. Also added new directories for baseline recordings and uploaded to github. 

Issues: Had issues yesterday with Wifi 6 AP not sending out 802.11ax protocol. Seems to have resolved itself as it currently is giving out that frequency. If the laptop is connected via Ethernet cable and tries to also connect via Wifi to AP, it will revert to 802.11ac instead of 802.11ax due to being connected to Router that is Wifi 5. If the laptop is connected directly to the AP via Wifi, then it’ll be 802.11ax.

Skills Acquired: Understanding rollback of AP when connected to router vs. ethernet connection.

Thoughts for Next Week: Get into tweaking these settings, 

# Sprint 3
> A weekly reflection for capstone that covers:

> - Summary of accomplishments, tasks worked on, tasks completed

> - Issues encountered and how you addressed them

> - Skills acquired or strengthened and lessons learned

> - Thoughts/ideas that may impact the next week of work on your Capstone

## Week 8

Summary: Was not able to accomplish as much as I wanted to this week due to it being right before leaving for Spring Break. Started research into hacking for WPA3 encryption and using OpenWrt to tweak settings for APs. Also talked with Katheryn Wright about blog post to use for final deliverable, it's called `Medium` and I will be starting to document my findings there soon.

Issues: N/A

Skills Acquired: N/A

Thoughts for Next Week: Continue to research into hacking/tweaking settings. Purchase IoT devices needed for baseline/tweaking. Start preparing for remaining Sprints.

## Week 9

Summary: Not much happened over the course of week 9. Spring Break occurred and I was able to finalize the Wifi hacking part of the Capstone Project. It will be a De-authentication Attack using Aircrack, which is a Kali Linux tool that will monitor the traffic on a Wifi network and can send Deauth Packets to a target, essentially "kicking" them off the network. This will require a Wifi USB Adapter that will be connected to my Laptop and ergo the Kali Box, which I had shipped and can now test with. I also tested TCP Dump, which is similar to Wireshark, but ONLY captures TCP/UDP traffic on a network.

Issues: The main issue that occurred over this week was not being able to get the monitoring to work with the Wifi Interface to monitor traffic on the network.

Skills Acquired: Kali Linux Aircrack and TCP Dump.

Thoughts for Next Week: Will hopefully get the Hacking to work next week, though a family emergence occurred so I am unsure what I will be able to get done.

## Week 10

Summary: Was able to get less done, the family emergency really took over my focus and time. And unfortunately a lot of issues occurred. First of all, I was not successful with my Wifi Hacking. Second was issues with Wifi 4 AP, it was not able to turn on/adopt to the network controller. And finally, I was not able to secure more IoT Devices by the end of this Sprint for Baseline, nor get into OpenWrt like I thought I was going into it. A lot of stuff is going to be pushed back to Sprint 4 unfortunately. 

Issues: I troubleshot that for about 6 hours and could not find any solutions as to why when I start the airmon-ng on wlan0, it doesn't create the monitoring interface to view the network. Anytime I tried it, it would just disconnect from the Wifi network and would have trouble reconnecting. This was due to the Network Manager detecting something was up, but anytime I would try to kill it, the entire network would go down and I wouldn't be able to continue with the Hack.

My second issue was with the Wifi 4 AP. This was due to the place I got it from not shipping a PoE Injector with it. I assumed that the PoE Injector I was using with my Wifi 5/6 AP would suffice, but it was too powerful for the Wifi 4 AP. I realized that the Wifi 4 AP needed 24Vs while the PoE Injector I had gave 50-60Vs. This caused it to not power on. My options now are to either ship back the Wifi 4 AP and get a new one from Unifi, or order a 24V PoE Injector. Both have their pros and cons, and I will make my decision in the coming days.

Skills Acquired: N/A

Thoughts for Next Week: Try and get Baseline and OpenWrt work done for Week 11 of Sprint 4. And then work on Hacking later on in Sprint 12/13. Will have to push to really get a lot done with little time left.

# Sprint 4
> A weekly reflection for capstone that covers:

> - Summary of accomplishments, tasks worked on, tasks completed

> - Issues encountered and how you addressed them

> - Skills acquired or strengthened and lessons learned

> - Thoughts/ideas that may impact the next week of work on your Capstone

## Week 11

Summary: Was finally able to get Aircrack to work! As well as getting the right PoE Injector for the Wifi 4 AP and it was able to successfully adopt to the network controller. The fix was for the Aircrack was to set my VMWare Workstation from NAT to Bridged and have my Laptop connected to the Wifi. From there, I could kill the Network Manager, start airmon-ng on wlan0, focus in on my Wifi connection, and send Deauth packets to devices on the network.

Issues: N/A

Skills Acquired: Aircrack and correct voltage readings.

Thoughts for Next Week: Going to move from Hacking to OpenWrt and try tweaking/overclocking the Wifi Settings. Will also baseline Wifi 4 AP now that it is working and get other IoT Devices to baseline.

## Week 12

Summary: This week involved a little bit of everything from Wifi Hacking on WPA2 and WPA3, Baselined Wifi 4 and set up other IoT Devices for Baseline, and researched into OpenWrt. There's updates on Kanban and [Capstone Stuff](https://github.com/seabar24/Capstone/tree/Home/Capstone%20Stuff) with each update described previously. 

Issues: One of the IoT Devices was discontinued so I was luckily able to find some others to use, but it was a little bit of downer due to the IoT Device being really cool. Another issue was with OpenWrt and trying to optimize it for Wifi 6. OpenWrt install doesn't seem like it's going to be too much trouble, it involves a SysUgrade download from there site, SSHing or SCPing into the Access Points with the file, running it, and then trying to Access the Access Points again which will take you to the OpenWrt Site. Wifi 4 and 5 Access Points have SysUpgrades, but the U6 Pro or Wifi 6 Access point is not supported by OpenWrt. I will research into finding an alternative solution for Wifi 6 specifically and continue with Wifi 4 and 5.

Skills Acquired: SSH Access to Access Point, IoT to Wifi Connection, getting network capture of De-authentication Attacks.

Thoughts for Next Week: Continue with OpenWrt installation and optimizing Access Points, Baseline remaining IoT Devices, finish up Wifi Hacking with Downgrade of WPA3 Attack and record it. Finally, research alternative solution for Wifi 6 Tweaking.

## Week 13

Summary: For this week, I was able to get OpenWrt working on my Wifi 5 AP. There was a lot of stress as one of the days I thought I completely broke my AP. But I was able to get it working and have it broadcasting its wifi signals. As for Baselining IoT Devices, I attempted to run iperf using the client IPs assigned to them in the Unifi Controller, but it would seem that I need iperf on the devices. So I tried gaining access to them via exploits and was able to get a package for iperf onto one of them. Though after this point I could not get it unzipped to start running iperf.

Issues: As mentioned previously, I attempted to gain access to one of the devices with success. But I was unable to actually unzip the iperf file in order to start running iperf. The other device I was unable to actually exploit and gain access to in time. 
	
Another issue is that while already stated that I could not get OpenWrt working for Wifi 6, it would appear that I might not be able to get Wifi 4 working as it would require a second Ethernet connection in order to directly connect it from the LAN Connection to the Laptop. Though there might be a way to have it directly connected to my Laptop while my Laptop is using a second Ethernet connection to connect to the same LAN. 

Skills Acquired: Exploitation research/methods into IoT Devices. OpenWrt installation and setup. 

Thoughts for Next Week: Going to focus this last week before presentation on finishing OpenWrt and Downgrade Attack for WPA3 as I think those are achievable. Though IoT baselining/tweaking may take a back seat. I will also need live recordings of: Deauth Attack and WPA3 Downgrade Attack. Also get a capture of tweaked settings with iperf on iPhone and Laptop.

As well as making a demo video/slide deck of my findings, Unifi Network Controller, OpenWrt Controller, and Overview/Explanation of my Capstone, the main differences between Wifi 4, 5, and 6. The security implementations (I.e WPA2/3, Protected Management Frames (PMF), other Encryption Methods, and etc.) As well as a final point on what I think about Wifi overall? Which is the best standard? What are some of the benefits over others? What are some of the disadvantages? Why should I care about the different Wifi Standards? All of these will be mentioned/presented in the final presentation for Capstone.