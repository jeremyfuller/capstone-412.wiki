Ricky - For this project, I will be using Wireshark to capture packets from the Wyze Camera and the Wyze light bulb. After, I will analyze the packets and use Nessus and OpenVAS to see if there are any vulnerabilities for both devices.

### Planning and Recon Phase
* Before I captured packets using Wireshark, I researched both devices to see if there were any vulnerabilites. Unfortunately, I didn't find any for the Wyze light bulb and I didn't find any vulnerabilities that weren't patched for the Wyze Camera. 

### Scanning 
* I used  used Nmap, OpenVAS, and Nessus. With Nmap, I found ports 80/tcp and 10002/tcp open. 
![Nmap Wyze Camera Ports](https://user-images.githubusercontent.com/47866785/87095758-508df500-c20f-11ea-8545-030e5cc42343.JPG)
With OpenVAS, I wasn't able to find any vulnerabilities for both devices. 
![OpenVAS Scan of Wyze Devices](https://user-images.githubusercontent.com/47866785/87096106-17a25000-c210-11ea-8ced-b8a9fd61bf41.JPG)
With Nessus, I wasn't able to find any vulnerabilities.

