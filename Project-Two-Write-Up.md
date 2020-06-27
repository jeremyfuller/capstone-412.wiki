## Pen Test The Sony Internet Player

In this project, Jeremy is looking to do an in depth analysis of the device (The NSZ-GS8). This analysis takes the form of a pen test. The ultimate goal of the pen test is to show how older IOT devices can quickly become weak points in a networks security. The pen test will be implemented ina  home network setting and from within the network, not outside it.

Initial Setup

- In order to complete this task I needed to buy a passive wiretap off the internet. The exact one I bought can be found here https://www.ebay.com/i/223859747763?chn=ps. In Addition to this a stable version of metasploit was needed as a way of ensuring any known vulnerabilities could be properly demo'd. This was Difficult because metasploit can run on windows but is missing a great deal of features and possible database connections. In response to this I made a kali live drive which comes pre-configured to have metaspoit.

Planning and Recon

- Conducted internet research on the device. This resulted in the discovery of a rootkit for earlier versions of the device. The main exploit in this kit was due to a hardware mod installed on the main pcb of the device and because I am on the new hardware version was unhelpful to me https://www.defcon.org/images/defcon-20/dc-20-presentations/Xenofex/DEFCON-20-Xenofex-Panel-Hacking-the-GoogleTV.pdf

Scanning

-  I used NMap Nessus and OpenVAS to scan the device, only Nessus found anything of note. However NMap was able to get a range of possible versions the OS could be running. Nessus belives that the device is running linux kernal 2.6 whereas NMap says it could also be as old as 2.16. 

- Nessus discovered that SSL version 2 and version 3 are supported by the device. This means that a Man in the middle attack could be  possible against the device. However im somewhat concerned because all out bound connections to apps are deteriorated. So demonstrating this might be difficult 

Gaining Access

- A DROWN attack might be possible Decrypting RSA with Obsolete and Weakened eNcryption
![DROWN_diagram1](https://user-images.githubusercontent.com/47867040/85625075-dd925500-b638-11ea-97c5-20204037ac1b.jpg)

Analysis

Ultimately it was very surprising the low number of 
https://user-images.githubusercontent.com/47867040/85910555-82ee2a00-b7ed-11ea-90ad-b2962b59406b.PNG



