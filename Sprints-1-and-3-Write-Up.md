Ricky - For this project, I will be using Wireshark to capture packets from the Wyze Camera and the Wyze light bulb. After, I will analyze the packets and use Nessus and OpenVAS to see if there are any vulnerabilities for both devices.

![Capstone Design Network Map](https://user-images.githubusercontent.com/47866785/88973750-9a558280-d285-11ea-8d96-15f63028aff6.png)

### Planning and Recon Phase
* Before I captured packets using Wireshark, I researched both devices to see if there were any vulnerabilites. Unfortunately, I didn't find any for the Wyze light bulb and I didn't find any vulnerabilities that weren't patched for the Wyze Camera. 

### Scanning 
* I used Nmap, OpenVAS, and Nessus. With Nmap, I found ports 80/tcp and 10002/tcp open on the Wyze Camera.  
![Nmap Wyze Camera Ports](https://user-images.githubusercontent.com/47866785/87095758-508df500-c20f-11ea-8545-030e5cc42343.JPG)
Nmap couldn't find any ports open on the Wyze light bulb. 
![Nmap Wyze light bulb](https://user-images.githubusercontent.com/47866785/87097842-0c512380-c214-11ea-9d2a-cb9fce5d1b66.JPG)

With OpenVAS, I wasn't able to find any vulnerabilities for both devices. 
![OpenVAS Scan of Wyze Devices](https://user-images.githubusercontent.com/47866785/87096106-17a25000-c210-11ea-8ced-b8a9fd61bf41.JPG)
With Nessus, I wasn't able to find any vulnerabilities for both the Wyze Camera and the Wyze light bulb.

**Wyze Camera**
![Nessus vulnerabilities Wyze Camera](https://user-images.githubusercontent.com/47866785/87096589-2e957200-c211-11ea-9d69-c694d8c53104.JPG)
**Wyze light bulb**
![Nessus vulnerabilities Wyze light bulb](https://user-images.githubusercontent.com/47866785/87096597-30f7cc00-c211-11ea-8be8-0a774a4b096d.JPG)

### Metasploit
* I wanted to see if there were any vulnerabilities for the Wyze Camera. I used the HTTP Header module in Metasploit and found that the Wyze Camera has 3 headers.
![Metasploit HTTP Header Wyze Camera](https://user-images.githubusercontent.com/47866785/87097348-fbec7900-c212-11ea-805a-2baa437ffaa8.JPG)

### Analysis and Reflection
I found it interesting that both devices didn't have any known vulnerabilities and that the Wyze light bulb didn't have any open ports at all when using Nmap. I found one open port on the Wyze Camera. I will proceed on researching more to see if Wyze has API support for both devices and conducting more Wireshark captures to see if there's any packets coming to and from my cell phone, the Amazon router, and the Wyze cloud. 
* Unfortunately, there's no API support for Wyze devices. Conducted a Wireshark capture and found mDNS packets coming from my cell phone. 




