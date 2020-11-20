> :bulb: This is a running narrative filled out at least weekly that captures your reflections and any notable events in your capstone since the last report. The purpose of this section is to provide a chronological record of your progress as opposed to discrete topic related notes.

# Week of June 17

Ricky - This week I've been trying to get Jim's new router that he gave me to work. It's a [Linksys Wireless-G Broadband router](https://www.linksys.com/us/support-product?pid=01t80000003KXPxAAO). I've been emailing him back and forth with suggestions on why his router doesn't have internet available. I've set the LAN static IP to 10.0.5.1/24 and the WAN interface to 192.168.1.250 with no luck. I've also set the gateway to 192.168.1.250 and still having trouble pinging 8.8.8.8 and browsing to google.com.
I recently got this [router](https://www.amazon.com/GL-iNet-GL-AR750S-Ext-pre-Installed-Cloudflare-Included/dp/B07GBXMBQF) from amazon that I'll ticker around with. 

Jeremy - This Week I continued to work on my GoogleTV. I installed Kali Linux on a usb drive and had my laptop boot from it. On kali I used a combination of nmap, metasploit, openvas and nessus scanning tools. nmap was able to get me the OS version of the device but even after trying some of the nse scripts like "--vuln" yielded no obvious faults in the device. After this I installed openvas on my laptop and did a couple scans of the device by ip address. This resulted in a single critical vulnerability being found. This vulnerability was that the device was no longer supported,  so that obviously didn't help. 

So I moved onto Nessus which doesn't work from a live drive, this I determined was because it was a 16gb drive and didn't have enough space to properly compile and install all the plugins. So after ~2 days of fiddling with nessus on my laptop I installed it onto my windows Desktop. I made a basic scan policy and created a basic custom scan and ran it against my entire network but targeted the device initially. The came back with a total of 73 vulnerabilities for the device, however, only 2 of these were labeled "high". These were that ssl 2.0 and ssl 3.0 connections are accepted by the device on ports 9551 and 9552. in fact almost all of the medium and low risk faults were due to the ssl and tls patterns being out of date. As of right now I dont know how I would exploit these vulnerabilities in any meaningful way from within the network.

# Week of June 24

Ricky - I'm still having trouble pinging 8.8.8.8 and browsing to google.com. I've tinkered with the router that I got from amazon with no luck either. I checked my home router settings and it's on a 255.255.248.0 subnet mask. Could this be the issue that's causing all this trouble?
* Changed the subnet mask on Jim's Linksys router to 255.255.248.0 and it still didn't work. 

# Week of July 1
Ricky - Connected Amazon router to home router via Ethernet cable. It works and I'm able to browse to google.com with no problems. I connected the Wyze camera and the Wyze light bulb to the Amazon router's Wi-Fi network with no problems at all. 

Jeremy - Finished the write up for sprint 2. Wrote a documentation portion for sprint 2 on the wiki and made a demo. Started making the issues and milestones for the smart tv. Will be cleaning up the wiki tomorrow. 

# Week Of July 15

Jeremy -  Finished the Pen Test for the smart tv, created the documentation and write up for sprint 3 and have mostly completed them. I didn't end up using metasploit for this sprint because no severe vulnerabilities were found on the tv.

Ricky - Completed both sprints 1 and 3 and completed the 

# Week Of July 22

Ricky - Wasn't able to capture packets from Wireshark for the Wyze light bulb. Going to look into the issue. Double checked that the IP address is correct when I filter it in Wireshark. Still strange that it's not showing up in Wireshark. 

Jeremy - completed the documentation, write up and demo. Cleaned up parts of the wiki.

# Week of July 29

Ricky - 7/27/20 Today, Jeremy tried to help me with my issue of using WinSCP to log into the router. I was able to SSH into the GL.iNet GL-AR750S Travel Router with his help. I will see if I can look to see if system logs will show the Wyze light bulb based on the Wyze light bulb IP address. Found the Wyze light bulb IP address in the System logs of the GL.iNet GL-AR750S Travel Router. It was only capturing DHCP packets. Updated our Wiki Home Page to a cleaner and professional look. 

Ricky - 7/31/20 I found in the system logs of the GL.iNet GL-AR750S Travel Router some DHCP packets. I could only find those packets when I had the ethernet cable connected from my old laptop to the Travel Router. 

Ricky - 8/1/20 I put a firewall rule to see if I can see just the logs coming from the Wyze light bulb. I think I did something wrong because it's not working. I will poke around at it some more.  

Ricky - 8/5/20 I updated our Wiki sidebar to include our Demos and Presentation. 

Ricky - 8/7/20 I found DHCP packets from the light bulb when the GL.iNet GL-AR750S Travel Router was connected to my home router for some reason under system logs when logged into the admin panel.

![GL-AR750S Router System Log DHCP Packets](https://user-images.githubusercontent.com/47866785/89724908-ee274080-d9d6-11ea-8c5d-612726a2f124.JPG)

Ricky - 8/10/20 I added an "About Us" page to our GitHub sidebar with our LinkedIn profiles. 

# Week of October 28
* Ricky - I took a little break from working on this over the Summer. 
I am able to SCP and SSH into the GL.iNter GL Travel Router. 
I adjusted the Firewall rules under the _Advanced_ settings in the Router interface so that logs show up under _syslog_. 
I installed tcpdump using _opkg install update_ and _opkg install tcpdump_.
This week, I will capture the Wyze camera and the Wyze light bulb on each interface to see where the packets are going using tcpdump. 

* Ricky - 10/30/20 Using the command _tcpdump -i wlan1 -w tcpdump.pcap_, I captured traffic for 5 minutes on the Wyze camera. I found four DNS packets going to AWS from the Wyze Camera. I will analyze the packets on the Wyze camera to see if I can pinpoint when I turned on the camera. I will also capture traffic on the Wyze light bulb tomorrow 10/31/20. 

![Wyze Camera DNS AWS](https://user-images.githubusercontent.com/47866785/97768903-e7532a00-1afc-11eb-9912-3e4e17c0e544.jpg)

# Week of November 11, 2020
* Ricky - I withdrew from CCC 412: ITS Capstone Senior Project and I'm taking next semester (Spring 2021) off. I will pick up where I left off in the Fall 2021 semester. 




