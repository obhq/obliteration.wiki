<h1 align="center">
  <b>Firmware Setup</b>
  <br>
  <sub><sup>A guide for completing the Firmware step of the Obliteration Wizard</sup></sub>
  <br>
</h1>

## Firmware Setup via FTP
### Prerequisites
- A PS4 with jailbreakable firmware, recommended is 9.00, the latest firmware with a jailbreak.
- 650~ MB of free disk space for Firmware.
- Computer and PS4 connected to the same network.

### Goldhen
This is the most common way to activate your PS4's FTP server as it is built into the jailbreak.

1. Activate FTP Server in the Goldhen Settings

https://github.com/obhq/obliteration/assets/45863583/cc76a763-22cf-42d5-be00-2490df530fd4

   Go to Settings, then Goldhen, Server Settings, and enable Enable FTP Server. You'll be give an IP address and a port number (Usually 2121)

2. Type the IP address and Port into the wizard.

![image](https://github.com/obhq/obliteration/assets/45863583/ab0539f0-bda9-4d36-8f51-7e5290fc9b72)

   Type the it into the format of IP:PORT. As shown above, I'd type in `192.168.86.37:2121` for my PS4.

   **DO NOT ENABLE `Explicit Decryption` FOR GOLDHEN! IT IS AUTOMATICALLY ENABLED.** 

3. Hit next, wait for the files to transfer, then enjoy!

   All files are transferred to a folder called /system within' the folder you selected.
   For example, if you selected your system directory to be `F:/stuff/`, your firmware would be stored inside of `F:/stuff/system`.

## Firmware Setup via Local Files
### Prerequisites
- A legally obtained firmware dump typically directly from a jailbroken PS4
- 650~ MB of free disk space for transferred Firmware.

### Steps
1. Proceed through the wizard until you reach the FTP transfer step.

![image](https://github.com/obhq/obliteration/assets/45863583/ede5f7e5-72ae-43aa-b141-3304436f61d3)

   REMEMBER the system path you selected in the wizard! You'll be transferring the firmware to that folder.

2. Close the wizard and open your previously picked system path.

![Screenshot 2023-11-12 233746](https://github.com/obhq/obliteration/assets/45863583/a394fa7d-dd12-47cc-a32f-75a25994b193)

3. Place firmware into the path under a folder named 'system', then enjoy!

![image](https://github.com/obhq/obliteration/assets/45863583/a07afe0b-f79e-4a30-b3dd-87c8d13854a6)
![image](https://github.com/obhq/obliteration/assets/45863583/f2f80319-778e-419a-bd00-c694893bb85a)

   As an example, if you selected your system directory to be `F:/stuff/`, your firmware should be stored inside of `F:/stuff/system`.

   Ensure the folder contains `common, priv, sys, and vsh`.