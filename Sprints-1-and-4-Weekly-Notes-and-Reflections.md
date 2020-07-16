Ricky - For this project, I will be using Wireshark to capture packets from the Wyze Camera and the Wyze light bulb. After, I will analyze the packets and use Nessus and OpenVAS to see if there are any vulnerabilities for both devices. 

# Day of July 2
* Completed research on both devices to see if there were any vulnerabilities that exists.

# Day of July 3
* Captured packets for one hour using Wireshark. Turned both devices on using the Wyze appplication on my phone. I filtered out the packets by the Wyze camera IP address 192.168.10.207 and only found UDP packets. I wanted to see if there were any packets coming from the Wyze light bulb IP address 192.168.10.124 and I found nothing. I will capture packets again, but I will turn both of the devices off and on to see if that does anything. 
* Looked at the second Wireshark capture and I got a bunch of DNS, HTTP, LLMNR, MDNS, SSDP, TCP, TLSv1.2, and TCP packets from both devices. 

# Day of July 4
* Used Nmap to see what ports are open. I found two open TCP ports for the Wyze camera: 80/tcp and 10002/tcp. I didn't find any open ports for the Wyze light bulb.
* Downloaded a Kali Linux iso from the website. Followed these [instructions](https://www.kali.org/docs/usb/kali-linux-live-usb-install/). Tried to flash it using Rufus and it didn't work since I kept getting an error message: "The device is in use by another process. Please close any other process that may be accessing the device. *c:\Windows\explorer.exe".

# Day of July 5
* I ran into some problems when trying to create a Kali Linux bootable USB drive. I used the tool Rufus and I encountered errors that said that it wouldn't run. I tried Etcher and it worked. Used Nmap to scan the Wyze devices for some open ports. Found two TCP ports open for the Wyze Camera: 80/tcp and 10002/tcp. I couldn't find any open ports for the Wyze light bulb. 

# Day of July 6
* Used OpenVAS to see if there were any vulnerabilities for both devices. I couldn't find any so I downloaded Nessus for Kali Linux. It was stuck when I was installing the plugins so I downloaded it for Windows. I wasn't able to find any vulnerabilities with Nessus. 

# Day of July 7
* Used Nessus again to see if there were actual vulnerabilities other than the ones I found under the "info" category. Unfortunately, I still found some under the same category. Created a new scan with plugins and still wasn't able to find any vulnerabilities.

# Day of July 9
* Looked at the Wyze forum and there's no API support for the Wyze devices unfortunately. 
  * https://forums.wyzecam.com/t/bulb-api-or-protocol-details/44691
  * https://forums.wyzecam.com/t/api-for-download-and-control/32845

* I also completed another Wireshark capture and I found 62 mDNS packets coming from my cell phone.
![Wireshark Capture Cell Phone Filter by IP](https://user-images.githubusercontent.com/47866785/87191575-b38c9400-c2c2-11ea-834c-c254673c9e63.JPG)

# Day of July 10
* I used _wget_ to see if I can grab the webpage for the Wyze Camera on port 80. This is what I got.
![Wget Wyze Camera Port 80](https://user-images.githubusercontent.com/47866785/87201279-c5376100-c2ed-11ea-9e37-427a39eba5e0.png)
* I browsed to http://192.168.10.207 and got to an empty webpage. 
![Wyze Camera Webpage](https://user-images.githubusercontent.com/47866785/87201379-f7e15980-c2ed-11ea-8ea0-3994b99c3577.png)
* I tried browsing to port 10002 on the Wyze Camera and couldn't get access to it. I tried _wget_ and I couldn't grab what was on that port.

![Wyze Camera Port 10002 Access Issue](https://user-images.githubusercontent.com/47866785/87202797-d635a180-c2f0-11ea-9280-e1b0ffbc33be.png)

![Wyze Camera Port 10002](https://user-images.githubusercontent.com/47866785/87202695-98d11400-c2f0-11ea-9a82-483b1613b0c3.png)

# Day of July 13 
* I found what the three different HTTP methods are for the Wyze Camera using the Nmap Scripting Engine. They are GET, HEAD, and POST.

![Nmap Wyze Camera HTTP Methods](https://user-images.githubusercontent.com/47866785/87629523-ba803000-c722-11ea-83a7-4a61258cb4ed.png)
* Also found that there's a possible Reverse Proxy on port 80 for the Wyze Camera. 
![Nmap Possible Reverse Proxy Wyze camera](https://user-images.githubusercontent.com/47866785/87631428-cbcb3b80-c726-11ea-97c1-da2e7055fd68.png)

![Nmap Wyze Camera Title of Webpage](https://user-images.githubusercontent.com/47866785/87633837-a42aa200-c72b-11ea-9a85-3bef32f0b097.png)

