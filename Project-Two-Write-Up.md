## Pen Test The Sony Internet Player (Google Tv)

In this project, Jeremy is looking to do an in depth analysis of the device (The NSZ-GS8). This analysis takes the form of a pen test. The ultimate goal of the pen test is to show how older IOT devices can quickly become weak points in a networks security. The pen test will be implemented in a home network setting and from within the network, not outside it.

### Network Diagram

- ![TV Adapter](https://user-images.githubusercontent.com/47867040/88159355-3115a580-cbdb-11ea-98a0-80d11585d5ed.png)

### Initial Setup

- In order to complete this task I needed to buy a passive wiretap off the internet. The exact one I bought can be found here https://www.ebay.com/i/223859747763?chn=ps. In Addition to this a stable version of metasploit was needed as a way of ensuring any known vulnerabilities could be properly demo'd. This was Difficult because metasploit can run on windows but is missing a great deal of features and possible database connections. In response to this I made a kali live drive which comes pre-configured to have metasploit.

### Planning and Recon

- Conducted internet research on the device. This resulted in the discovery of a rootkit for earlier versions of the device. The main exploit in this kit was due to a hardware mod installed on the main pcb of the device and because I am on the new hardware version was unhelpful to me https://www.defcon.org/images/defcon-20/dc-20-presentations/Xenofex/DEFCON-20-Xenofex-Panel-Hacking-the-GoogleTV.pdf

### Scanning

-  I used NMap Nessus and OpenVAS to scan the device, only Nessus found anything of note. However NMap was able to get a range of possible versions the OS could be running. Nessus believes that the device is running linux kernal 2.6 whereas NMap says it could also be as old as 2.16. 
![NMAP_diagram1](https://user-images.githubusercontent.com/47867040/85911109-eb8ad600-b7f0-11ea-94ca-08ccf5e1bdc1.PNG)
Following this I launched subsiquent scan to see if nmap could discover any obvious vulnerabilities to no avail.
![sv](https://user-images.githubusercontent.com/47867040/85911187-a1562480-b7f1-11ea-84b4-9e43d74151f7.PNG)
![svv](https://user-images.githubusercontent.com/47867040/85911248-145f9b00-b7f2-11ea-963b-c26bfa065e2b.PNG)


Following a subsequent attempt to use openvas to find things that nmap couldn't which got the same results I installed Nessus on my laptop and then on my windows desktop which was what I ended up using.
![ness](https://user-images.githubusercontent.com/47867040/85911339-ac5d8480-b7f2-11ea-9764-1cc6c4e32d7d.PNG)
- Nessus discovered that SSL version 2 and version 3 are supported by the device. This means that a Man in the middle attack could be  possible against the device.
- Screen caps for the scan can be found here. https://github.com/jeremyfuller/capstone-412/issues/19

### Gaining Access

- A DROWN attack might be possible. Decrypting RSA with Obsolete and Weakened encryption
![DROWN_diagram1](https://user-images.githubusercontent.com/47867040/85625075-dd925500-b638-11ea-97c5-20204037ac1b.jpg)

### Gaining Access - Poodle attack

Poodle stands for Padding Oracle On Downgraded Encryption Vulnerability. This a vulnerability discovered in 2014 that is used during MITM attacks.
Its an inherent vulnerability that allows someone to decrypt the communication in 256 tries if the server is allowed to send the same transmission that many times over a new ssl connection

Although this wouldn't give an attacker access to the tv it would allow them an easy way of decrypting communications to and from the device which could leed to login information being stolen


### Analysis-Reflection

Compared to my other device, this one is more worrying because it has all the same problems as the tv adapter and it is still being used for its intended purpose.
Not only that, it is even more susceptible to MITM attacks that the other device and its even communicating on the web even when you're not actively using it, making always actively vulnerable unless its powered off.

 





