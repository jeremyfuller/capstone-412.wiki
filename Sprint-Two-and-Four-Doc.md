## NMAP install
For this test I used a windows machine. The process for getting this cli tool is very simple.
- Browse to https://nmap.org/download.html
- Go to the downloads section and dowanload the windows self installer
![nmm](https://user-images.githubusercontent.com/47867040/86202097-51e46100-bb2f-11ea-9481-aa7ffd578ebb.PNG)
- The limitations for nmap on windows machines are that it has troubling scanning its loopback address (127.0.0.0) and that some features are unsupported on wireless interfaces. Both devices for the test were on a wired etherent connection so this is irrelevent.
-Run the Installer, install all components, choose a location ect
-Launch an admin cmd and it should be ready to be used.
## OpenVas Install
- Comes Pre installed on Kali. 
- Launch It as a service from the Cli as a super user 

## Metasploit install for windows and Kali
### For Kali 
- It comes prepackaged on all new kali releases so all you need to to run mfsconsole as a superuser
### For Windows (this ended up not being used to due to missing databases)
- Step one is browse to http://windows.metasploit.com/metasploitframework-latest.msi and download the installer
- Before installing the file you need to disable your anti virus and windows defender. This is because when installing the file any anti virus will get innumerable amounts of false positives.

![nnnn](https://user-images.githubusercontent.com/47867040/86202738-1f3b6800-bb31-11ea-8479-a6fa711e1c53.PNG)
![meta](https://user-images.githubusercontent.com/47867040/86202810-4eea7000-bb31-11ea-83ba-6a511b564985.PNG)
- That being said kali is definitly the way to go and going forward this wont be used and uninstalled becuase of the numerous compromises needed to install and ise it on a windows platform. 

- After installing the program go to the file destination and run the mfsconsole.bat 

## Windows Nessus install and Configuration
- Make a tenable account, and save your activation key for Nessus Essentials
- Download Nessus Essentials from https://www.tenable.com/downloads/nessus ( Its easier to do this if you're currently logged into your account
- Go through the install wizard
- A page Should be brought up in your browser with a log in.

![ness](https://user-images.githubusercontent.com/47867040/85911339-ac5d8480-b7f2-11ea-9764-1cc6c4e32d7d.PNG)
- Once youve logged in make a new policy to cover any new scans you make. 


