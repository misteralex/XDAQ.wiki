[XDAQ on Ubuntu GNU/Linux](http://goo.gl/OOnqUK)

XDAQ Ubuntu Installation HOWTO

The XDAQ Starter provided with XDAQ allows users to fully configure a naked Ubuntu environment as Virtual Appliance (i.e. a ready-to-run virtual machine image) or as Linux expansion for research purposes. 

### 1. XDAQ as Ubuntu Virtual Appliance
### 2. XDAQ as expansion for Ubuntu GNU/Linux hosts

***

### 1. XDAQ as Ubuntu Virtual Appliance

**Here main steps to build properly XDAQ on your favorite Ubuntu virtual context**

**1. Install VMware Player** following standard set up procedure with default options (update your existing
installation to the latest version). VMware Player Plus is licensed for commercial use but if you simply want
to learn about virtual machines or run virtual machines at home you can always use VMware Player for free (for personal use).

Please consider the package for Windows hosts released from VMware for [Microsoft Windows 32 bit Platforms](https://my.vmware.com/fr/web/vmware/free#desktop_end_user_computing/vmware_player/6_0|PLAYER-606|product_downloads) or latest version for [Microsoft Windows 64 bit Platforms](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/7_0|PLAYER-710|product_downloads). Install your favorite VMware Player
and build your XDAQ environment.

**2.** Get latest **Ubuntu 15.10 Wily** image from Ubuntu website or get your favorite Ubuntu image from [www.ubuntu.com > Download > Ubuntu Desktop > Ubuntu 15.10](http://www.ubuntu.com/download/desktop)

More details about Ubuntu GNU/Linux installation support are also available at [www.embeddedrevolution.info > XDAQ > Ubuntu](http://goo.gl/OOnqUK)

I checked XDAQ over following **Ubuntu** releases

**2.1** [Minimal iso image - Ubuntu GNU/Linux 15.10 (Wily) (32-bit)](https://help.ubuntu.com/community/Installation/MinimalCD) [Ubuntu 15.10 "Wily Werewolf", 34MB mini.iso](http://archive.ubuntu.com/ubuntu/dists/wily/main/installer-i386/current/images/netboot/mini.iso)

**2.2** [Desktop image - Ubuntu GNU/Linux 15.10 (Wily) (32-bit)](http://releases.ubuntu.com/15.10/) [ubuntu-15.10-desktop-i386.iso (32-bit PC i386 image)](http://releases.ubuntu.com/15.10/ubuntu-15.10-desktop-i386.iso)

**2.3** [Desktop image - Ubuntu GNU/Linux 15.04 (Vivid) (32-bit)](http://goo.gl/Mxz39p) 

**2.4** [Desktop image - Ubuntu GNU/Linux 14.04.3 (Trust Tahr) (32-bit)](http://goo.gl/Mxz39p)

Please let me know how it works over other versions. Otherwise get a Linux Ubuntu image online (e.g. from [OS Boxes](http://embeddedrevolution.info/p/xdaq-ubunut-gnulinux.html)) and install it through your favorite virtual environment (e.g. VMware, VirtualBox). 

**3. Design an Ubuntu virtual appliance**.

**3.1** Start VMware Player and setup a new virtual host from Ubuntu image (e.g. MS Windows > C:\UBUNTU_15_10\mini.iso).
 
**3.2** Create a virtual Ubuntu host from VMware Player > Player > File > New Virtual Machine... > New Virtual Machine Wizard > Install disc image (iso) > Select "mini.iso". Then finalize wizard process following default options.

Finally restart your new Ubuntu virtual host, access as user (e.g. _arduinodev_) and open a **Terminal**.
 
**4.** **Install XDAQ**. First of all check standard Git tool <git> or install the package as Superuser

    sudo apt-get install git

Then install XDAQ from GitHub

    git clone git://github.com/misteralex/XDAQ

**5.** **Install VMware Tools**. From XDAQ Tools setup the virtual environment as follow:

**5.1** VMware Player > VMware > Manage > Install VMware Tools...
    
> **WARNING** 
> It could give the error: Installing VMware Tools fails (VMware Tools installation fails when Easy Install is in progress).

> In this case follow the solution provided from VMware Support: [VMware Tools installation fails when Easy Install is in progress (1017687)](http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=1017687)

**5.2** from Terminal execute following XDAQ instructions and restart the virtual appliance  
    
    cd XDAQ/Tools
    sudo ./xdaq-setup-vmware.sh -install
    
             
**6.** **Install Arduino IDE**

    cd XDAQ/Tools
    sudo ./xdaq-setup-arduino.sh -install


**7.** **Install Eclipse**

    cd XDAQ/Tools
    sudo ./xdaq-setup-eclipse.sh -install


Finally Ubuntu as virtual appliance is ready for Arduino development and data analysis.



### 2. XDAQ as expansion for Ubuntu GNU/Linux hosts

**1.** Access to your Ubuntu host from a Terminal

**2.** **Install XDAQ**. First of all check standard Git tool <git> or install the package as Superuser

    sudo apt-get install git

Then install XDAQ from GitHub

    git clone git://github.com/misteralex/XDAQ

**3.** Execute **XDAQStarter**: as XDAQ user (e.g. arduinodev) **or** install directly Arduino IDE and related tools 
    
    cd XDAQ
    ./XDAQStarter

**3.1** **Install Arduino IDE**

    cd XDAQ/Tools
    sudo ./xdaq-setup-arduino.sh -install

**3.2** **Install Eclipse**

    cd XDAQ/Tools
    sudo ./xdaq-setup-eclipse.sh -install


Finally Ubuntu is ready for Arduino development and data analysis.



***

Here an overview of [XDAQ](http://goo.gl/OOnqUK) starter tool
![XDAQ Overview](http://1.bp.blogspot.com/-mu0HnGSRQVM/ViZsUgbkUNI/AAAAAAAAH6E/3zqP47tvlzE/s1600/IMG-xdaq-setup-overview-1.jpg)

