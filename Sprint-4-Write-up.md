## Pen Test for Samsung model UN50F6400AF smart tv

In this project, Jeremy is looking to do an in depth analysis of the Samsung model UN50F6400AF smart tv. This  tv debuted in 2013 for a list price of around $2100. This analysis takes the form of a pen test. The ultimate goal of the pen test is to show how older IOT devices can quickly become weak points in a networks security. The pen test will be implemented in a  home network setting and from within the network, not outside it.

Network Diagram


![Smart Tv](https://user-images.githubusercontent.com/47867040/88159576-78039b00-cbdb-11ea-9eda-095feac0f5fc.png)

### Initial Setup

I used the same network tap that I used for the Tv adapter. I decided to stop using openVas as in the previous pentest it was a waste of time that didn't garner any results. Instead going forward I used Nmap and Nessus as my primary scanning tools. As a result of this Kali was only used for metasploit in this part of the project.

### planning and Recon

Initial research on the device came up with very little. Searching found me examples of smart tvs with security vulnerabilities but none of these were my specific model. I did get very close however. The model directly previous to this the, Samsung UN49MU8000 had a serious vulnerability regarding what kind of applications are allowed by the OS to run "The vulnerability on the Samsung UN49MU8000 appears when a user installs its corresponding Tizen remote control smartphone app. If the user opens a malicious webpage on the same smartphone, the cyber attacker who controls the web page can acquire the same access to the Samsung UN49MU8000 that they can acquire to TCL 55P605 by using a simpler cyberattack method." https://threatvector.cylance.com/en_us/home/many-popular-smart-tvs-have-serious-vulnerabilities.html. This doesn't correspond to my  model because the remote on my model, doesn't even have an app and instead is just a remote with microphone capabilities.

### WireShark Capture

I used wireshark to analyze the traffic that the tv sent out and recieved. The main takeaways from the capture were:
* The tv will occasionally make tcp connections regardless of user input. 
* These connections are all through the apps that are installed on the tv
* An example  of this is the tcp connection to  13.249.34.150, this is unable to be browsed to on computers because it is connected to an app on the tv.
* All traffic outbound and inbound is encrypted after the key exchange. Before this exchange the tv only sends outs notification packets to the applications it wants an exchange with. 
![wire1](https://user-images.githubusercontent.com/47867040/88223172-09ebc200-cc35-11ea-99e0-4c3b0f251627.PNG)

### Scanning
NMap:
* First I did an os scan and it returned it was running a linux kernel somewhere between 2.6 and 3.1 this was counter to what a latter nessus scan showed.

![nmap2](https://user-images.githubusercontent.com/47867040/88220939-b2982280-cc31-11ea-8be5-4aebaaa0f8b3.PNG)
* I ran a full vuln scan as well as a vuln dos scan against the machine next
* The ddos scan  returned that  port 80 was “probably" vulnerable to a slowloris attack however all other open ports were not. 443,  4443 and 7676
* The vuln scan showed possible vulnerabilities regarding  slowlaris, ccs injection, weak key exchange strength and the ssl Poodle exploit 
![nmap2 3](https://user-images.githubusercontent.com/47867040/88223839-1de3f380-cc36-11ea-953b-d2eeedbb5e64.PNG)
![nmap2 4](https://user-images.githubusercontent.com/47867040/88223849-23413e00-cc36-11ea-8fcf-7ae4ebe37937.PNG)
![NMAP2 5](https://user-images.githubusercontent.com/47867040/88223858-29cfb580-cc36-11ea-89c4-e70b50f1405c.PNG)
![nmaP3](https://user-images.githubusercontent.com/47867040/88223869-2ccaa600-cc36-11ea-9ca8-94184f741c24.PNG)



After this scan I moved onto nessus to see if it found the same vulnerabilities.

### Nessus:

![cap1](https://user-images.githubusercontent.com/47867040/88224031-6b606080-cc36-11ea-9b2d-f41694243cdf.PNG)
Unlike nmap nessus found with 59 percent certainty that the device was running linux kernel version 3.5. 3.8 3.9 or 3.10. NMap that it was significantly older. 
The initial breakdown was very simular to the tv adapter, in terms of the number of each set. There were 2 high level, around 15 medium and 2 low severity and the rest being informational.

![cap2](https://user-images.githubusercontent.com/47867040/88224029-6b606080-cc36-11ea-922c-8996f3b98e28.PNG)


![ccap3](https://user-images.githubusercontent.com/47867040/88224026-6ac7ca00-cc36-11ea-80d1-0865bab50dc0.PNG)
![cap4](https://user-images.githubusercontent.com/47867040/88224032-6b606080-cc36-11ea-9854-0ba224b7635d.PNG)
Just like with the tv adapter, the device accepts ssl 2.0 and 3.0 connections. This leaves it vulnerable to MITM attacks

![cap5](https://user-images.githubusercontent.com/47867040/88224027-6b606080-cc36-11ea-8d66-2cbf627ec9c2.PNG)
![cap7](https://user-images.githubusercontent.com/47867040/88224025-6ac7ca00-cc36-11ea-9b1a-7bb5cfbf9144.PNG)

![cap6](https://user-images.githubusercontent.com/47867040/88224030-6b606080-cc36-11ea-80d6-65c73590fddf.PNG)
Also the ciphers it uses in its ssl transmissions are inadequate (Bar Mitzvah and Sweet32)
Bar mitzvah is rc4 which means that given enough examples of the cipher text a plaintext version could be derived
Sweet32 is a medium strength encryption method that can be exploited as well

![cap8](https://user-images.githubusercontent.com/47867040/88224021-6ac7ca00-cc36-11ea-84d1-5bcd995600a1.PNG)
### Gaining Access - Poodle attack

Poodle stands for Padding Oracle On Downgraded Encryption Vulnerability. This a vulnerability discovered in 2014 that is used during MITM attacks.
Its an inherent vulnerability that allows someone to decrypt the communication in 256 tries if the server is allowed to send the same transmission that many times over a new ssl connection

Although this wouldn't give an attacker access to the tv it would allow them an easy way of decrypting communications to and from the device which could leed to login information being stolen
![cap9](https://user-images.githubusercontent.com/47867040/88224023-6ac7ca00-cc36-11ea-8546-fd8ff8609c24.PNG)

### Analysis-Reflection

Ultimately I found it very odd that, despite the age and loss of support for the device, that it was as tightly buttoned up as it was. For example Netflix and other apps which bring up a logon prompt are not only depreciated, they don't even a display or establish a connection to the page that in the event of an ssl or tsl encryption failure, would even end in the loss of credentials. This led to an unfortunately abrupt end to the pen test with no easily viable way forward. This is ultimately good news to hear though, since these things can easily go by sitting on shelves turned on and connected either through wifi or Ethernet
 




