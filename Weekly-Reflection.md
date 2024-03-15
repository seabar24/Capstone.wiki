# Sprint 1
> A weekly reflection for capstone that covers:

> - Summary of accomplishments, tasks worked on, tasks completed

> - Issues encountered and how you addressed them

> - Skills acquired or strengthened and lessons learned

> - Thoughts/ideas that may impact the next week of work on your Capstone

## Week 2
Summary: This week's tasks that got completed were: meeting with Joe Eastman and purchasing the hardware. Once the hardware is in, the project can get into motion. The meeting with Joe consisted of catching up about the project and where to go from here. Joe suggested this sprint to have the hardware in and setup for the demo in week 3; as well as "prettying up" the Github page with other automated tasks for the next couple of sprints.

Issues: none

Skills Acquired: none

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

Skills Acquired: None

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

Summary:

Issues:

Skills Acquired:

Thoughts for Next Week:

## Week 10

Summary:

Issues:

Skills Acquired:

Thoughts for Next Week:

# Sprint 4
> A weekly reflection for capstone that covers:

> - Summary of accomplishments, tasks worked on, tasks completed

> - Issues encountered and how you addressed them

> - Skills acquired or strengthened and lessons learned

> - Thoughts/ideas that may impact the next week of work on your Capstone

## Week 11

Summary:

Issues:

Skills Acquired:

Thoughts for Next Week:

## Week 12

Summary:

Issues:

Skills Acquired:

Thoughts for Next Week:

## Week 13

Summary:

Issues:

Skills Acquired:

Thoughts for Next Week: