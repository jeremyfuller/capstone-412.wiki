Ricky - For this project, I will be using Wireshark to capture packets from the Wyze Camera and the Wyze light bulb. After, I will analyze the packets and use Nessus and OpenVAS to see if there are any vulnerabilities for both devices.

### Planning and Recon Phase
* Before I captured packets using Wireshark, I researched both devices to see if there were any vulnerabilites. Unfortunately, I didn't find any for the Wyze light bulb and I didn't find any vulnerabilities that weren't patched for the Wyze Camera. 

### Scanning 
* I used Wireshark to capture traffic from the Amazon GRT router and the Wyze devices. I also used Nmap, OpenVAS, and Nessus. With Nmap, I found ports 80/tcp and 10002/tcp open. With OpenVAS, I wasn't able to find any vulnerabilities for both devices. With Nessus, I wasn't able to find any vulnerabilities.
