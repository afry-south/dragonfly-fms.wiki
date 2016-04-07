## Disclaimer and prerequisites 
This tutorial assumes that you use a Debian based Linux distribution in your computer. If you use something else you are free to amend the information of your solution to the different sections. Please update if some sections are updated or outdated, otherwise this wiki will contain disinformation and be counterproductive.

## Install and configure git

The source code of the fms project is hosted [here](https://github.com/afconsult-south/dragonfly-fms).

Make sure you have git installed on on your computer. If you are new to git or are uncertain of the procedures look at this [page](https://www.howtoforge.com/tutorial/install-git-and-github-on-ubuntu-14.04/).

You must either use SSH or HTTPS to clone the fms git. Visit this [page](https://gist.github.com/grawity/4392747) if you don't know witch to use. SSH might be preferable for simplicity reason, but the choise is yours.

The clone command for SSH is:

`git clone git@github.com:afconsult-south/dragonfly-fms.git`

The clone command for HTTPS is:

`git clone https://github.com/afconsult-south/dragonfly-fms.git`

## Install eclipse

1. Make sure you have a version of Java installed on your computer that is compatible with eclipse 4.5 (Mars). Minimun java 7 JRE/JDK is required. Download java software [here](http://www.oracle.com/technetwork/indexes/downloads/index.html).
2. Download Eclipse 4.5 for [Linux 64bit](https://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-linux64.tar.gz) or [Linux 32bit] (  https://www.eclipse.org/downloads/download.php?file=/oomph/epp/mars/R1a/eclipse-inst-linux32.tar.gz)
and install in suitable area. If you are uncertain, use your home folder witch is the default option.

### EGit Eclipse plug-in for Git
1. In Eclipse, go to _Help->Install new software..._.
2. Enter _http://download.eclipse.org/egit/updates_ in the _Work with_ field and press enter.
3. Install the _Eclipse Git Team Provider_ plug-in
4. Make sure the project is connected to the version control system by right-clicking the project in Eclipse and going to _Team->Share project_. If the project is already shared, all version control operations should already be visible, but if not, share the project.

If your repository has already been cloned to the hard drive, go to `File->Import->Git->Projects from Git->Next->Existing local repository` and select the folder where the `.git` folder of your cloned repository resides.

### Eclipse workspace
#### Workspace configuration
Before using your Eclipse workspace, some recommended settings for it are provided here. All settings explained here are accessed in Eclipse by going to _Window->Preferences_. Most of the suggested settings listed in this section can also be set as project-specific settings. If you do not wish to set these settings for the entire workspace, wait until you have the project in place and edit these settings as project specific.

#### Set auto-save when build and text encoding
In the _Preferences_ menu, go to General->Workspace_

modify accordingly:
 
![General - Workspace](https://github.com/afconsult-south/dragonfly-fms/blob/master/wiki/images/workspace.png)

#### Editor Settings
In the _Preferences_ menu, go to _General->Editors->Text Editors_.

modify accordingly:
 
![General - Editors - TextEditor](https://github.com/afconsult-south/dragonfly-fms/blob/master/wiki/images/Texteditor settings.png)

#### Set code style formatter
In the _Preferences_ menu, go to _C/C++-> Code Style->Formatter_. 
modify accordingly: 

![C/C++ - Code Style - TextEditor](https://github.com/afconsult-south/dragonfly-fms/blob/master/wiki/images/Code style formater.png)


#### Build console settings
In the _Preferences_ menu, go to _C/C++->Build->Console_.

modify accordingly:
 
![C/C++ - Build - Console](https://github.com/afconsult-south/dragonfly-fms/blob/master/wiki/images/console.png)

#### Enable launching of previously launched application
In the _Preferences_ menu, go to _Run/Debug_. 

modify accordingly:
 
![Run/Debug - Launching](https://github.com/afconsult-south/dragonfly-fms/blob/master/wiki/images/Launch.png)

### The A20 Olinuxino Micro board
A20 Olinuxino Micro, Revision E, is the hardware platform used in the Flight Control system, FMS.
Visit the Olimex webpage here https://www.olimex.com/wiki/A20-OLinuXino-MICRO.
Note that the hardware described is revision F and not revision E that we are using. There are some pinout differences, see below connecting FMS to FCB. 
 
#### Install Linux image
* Download the official Debian release torrent for A20 OLinuxino Micro [here.](https://www.olimex.com/wiki/images/b/b4/A20_OLinuxino_Micro_debian_34_90_release_10.torrent) 
* Use p7zip package. If you haven't installed 7zip then type 
`apt-get install p7zip`
* Copy your image file in your directory and unzip it with: 
`7za e A20_OLinuxino_Micro_debian_34_90_release_10.7z`
The output should be a new 4GB file named A20_OLinuxino_Micro_debian_34_90_release_10.img
* Put 8 or 16 GB SD card in your card reader and type `ls /dev/mmc*`
Then press two times TAB you will see your sd device like mmcblk0. Note that some of these devices can be your harddrive so make sure you know which one is your SD card before you preceed.

Once you know which device is your SD card like mmclbk0. Use this device in the reference for the dcfldd command. 

`dcfldd if=A20_OLinuxino_Micro_debian_34_90_release_10.img of=/dev/mmclbk`

#### Start A20 OLinuxino Micro board
* Remove all cables from the A20 OLinuXino Micro board.
* Insert the SD card with image file on the corresponding slot.
* Power up the board. Make sure that the red and green LED's are powered on.
* When the green LED is blinking, insert the micro USB cable to the board. 
* Ping the board over USB by using: 

`ping 192.168.2.1`

* If successful use SSH to access the Linux image on the SD card using: 

`ssh root@192.168.2.1`

* When prompted for password enter `olimex`.
* _Note: the serial communication over USB is very slow_
* When connection to the board has been established, enable DHCP for eth0. Modify _/etc/networks/interfaces_ accordingly to enable DHPC. 

#### Connecting to the FMS-board via ethernet
The board has been given the hostname "fms-board" on the network. Use ssh to log on to the board:
ssh root@fms-board
password:dragonfly

#### Installing the 3G modem on the fms-board
TP-Link ma260, 3G modem has been chosen for the project. To install on fms-board:
- Install libusb:
  - apt-get install libusb-1.0-dev.
 
- Download and install the usbmode_switch software from www.draisberghof.com:
  - Download usb-modeswitch-2.3.0.tar.bzz, extract, make install.
  - Download usb-modeawitch-data.tar.bzz, extract, make install.

- Download Sakis3G software from http://www.sakis3g.com. Follow the instructions to download.

- Run the script modem_config.sh that configures the USB port as modem and configures the connected modem according to specifications in the script:
  ./modem_config.sh

- Check the connection: ifconfig.
  Also check the connection to internet without the ethernet cable connected.

#### Connecting FMS to FCB
To be able to communicate between the Flight Management System, FMS, and the Flight Control Board, FCB, the UARTs of each boards must be connected. When the FMS and FCB are mounted in the quadcopter the pins for TX and RX are connected via the connector board.  
Otherwise the they should be connected according to picture below:  
FMS board, RX UEXT2 connector pin7(PI19) -> FCB board, TX pin PA3  
FMS board, TX UEXT2 connector pin8(PI18) -> FCB board, RX pin PA2  
(NOTE! connector pin7/8 i revision E has been swapped(erroneously?) to pin3/4 in revision F) 

To be able to use the I/O pins they must be enabled by the linux kernel. They are enabled during boot according to the script.bin file. The script.bin file is located in /boot/ directory on the target and is a link to a file in a directory below for convenience. This file is generated from another file, fex-file which is readable.
The current script.bin/fex-file is checked into Git.
The tool for generating the script.bin from the fex-file is called sunxi-tools and can be downloaded from internet.

![](https://github.com/afconsult-south/dragonfly-fms/blob/master/wiki/images/FMS-FCB.jpg)

#### Connecting the charger to the FMS 
To communicate with the onboard battery charger it is needed to install the driver:  
https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx#linux   
Follow the instructions in the package. The charger should be connected with a USB cable and should appear as a USB unit.

#### Upgrade from Wheezy (Debian 7) to Jessie (Debian 8)
* First fully update your current Wheezy Debian system:

`apt-get update`

`apt-get upgrade`

`apt-get dist-upgrade`

* When ready with the above update _/etc/apt/sources.list_:

`sed -i 's/wheezy/jessie/g' /etc/apt/sources.list`

* Update thereafter the upgraded packages for Jessie:

`apt-get update`

`apt-get upgrade`