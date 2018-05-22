**NOTE: the instructions below are a work in progress and should not be used.**
**Please refer to this [forum post](https://forum.bela.io/d/251-trying-to-compile-bela-projects-in-eclipse-not-working/9) for further help until this page gets fixed.**
**Contributions back to this page are welcome: any GitHub user can edit the wiki.**


# Compiling Bela projects in Eclipse

### Test Image

[[/Images/ECLIPSE/DebugMain.png]]
[[/Images/ECLIPSE/DebugCommon.png]]



**NOTE: the instructions below are not up to date and may not work out of the box for you.**
**Please refer to this [forum post](https://forum.bela.io/d/251-trying-to-compile-bela-projects-in-eclipse-not-working/9) for further help until this page gets fixed.**
**Contributions back to this page are welcome: any GitHub user can edit the wiki.**


# Compiling Bela projects in Eclipse

This document contains information on how to compile the Bela software and upload it onto the BeagleBone Black.

## Required tools

This document assumes you have the following tools installed:

### On Linux

Requires:
* Working Linux system, either running natively or on a virtual machine
* Mercurial version control system (http://mercurial.selenic.com). Available as a package in most Linux distributions.
* arm-gcc hardfp compiler toolchain (i.e. `arm-linux-gnueabihf-gcc` and similar. On Ubuntu, these can be installed from packages:
````
sudo apt-get install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf
````
* Eclipse IDE (http://www.eclipse.org), including the C/C++ development tools
* xenomai libraries and include files are already on the BBB's SD card. You can copy them over to your machine as follows:
```
cd ~
ssh root@192.168.7.2 "cd /usr/; tar -zcvf ~/xenomai.tar.gz xenomai" 
rsync -avz --remove-source-files root@192.168.7.2:xenomai.tar.gz .
cd  /usr/arm-linux-gnueabihf/include/
sudo tar -xvf ~/xenomai.tar.gz
rm ~/xenomai.tar.gz
```

* Make sure that the following line is in your Eclipse project's includes
```
/usr/arm-linux-gnueabihf/include/xenomai/include
```
and the following line is in your Eclipse project's libraries search path
```
/usr/arm-linux-gnueabihf/include/xenomai/lib
```

### On a 64bit MacOS X

* You can get the arm cross-compiler toolchain from [here](http://bela.io/downloads/gcc-linaro-arm-linux-gnueabihf-2014.04_mac.pkg), which will place the binaries into your /usr/local/linaro/arm-linux-gnueabihf/bin/ folder
* xenomai libraries and include files are already on the BBB's SD card. You can copy them over to your machine as follows:
```
cd ~ &&\
ssh root@192.168.7.2 "cd /usr/; tar -zcvf ~/xenomai.tar.gz xenomai/include xenomai/lib lib/arm-linux-gnueabihf/libsndfile.*" &&\
rsync -avz --remove-source-files root@192.168.7.2:xenomai.tar.gz . &&\
cd /usr/local/linaro/arm-linux-gnueabihf/include &&\
sudo tar -xvf ~/xenomai.tar.gz &&\
sudo mv lib/arm-linux-gnueabihf/libsndfile.*  ../lib/ &&\
sudo rm -rf lib &&\
sudo rm -rf ./include &&\
rm ~/xenomai.tar.gz
```

* Make sure that the following lines are in your Eclipse project's includes
```
/usr/local/linaro/arm-linux-gnueabihf/include/xenomai/include
```
and the following line is in your Eclipse project's libraries search path
```
/usr/local/linaro/arm-linux-gnueabihf/include/xenomai/lib/
```

### Other operating systems

You have several options:
* find your own way and share it here
* use the Ubuntu VirtualBox image provided [ask for link].
* compile on the board using either the [IDE](Bela IDE) or the [Bela scripts](Interact with Bela using the Bela scripts
).

## Getting started

* Make sure you own a copy of the Bela files, if you do not already:
````
git clone git@github.com:BelaPlatform/Bela.git
````
* Launch Eclipse and select a workspace (creating one if necessary).
* In the Eclipse menu bar, choose _File -> Import..._. Within the dialog box that appears, choose _General -> Existing Projects into Workspace_. Click _Next_.
* Click the button _Select root directory_ and choose the path to the Bela repository you just cloned.
* Make sure the `Bela` project is selected, and under Options, untick _Copy projects into workspace_. Click _Finish_ to complete the project import.

## Compiling the Bela project

* In Eclipse, right-click on the `Bela` project folder in the left-hand column, and choose _Build Project_. (If you don't see the list of projects, make sure the C/C++ Perspective is active in Eclipse, and choose _Window -> Show View -> Project Explorer_.)
* The project should compile without errors, and the results should be visible in the Console tab (typically in the bottom pane of the window)
* If any errors arise, check that you have all the dependencies installed, both header files and libraries.

## Copying Bela binaries to the BeagleBone Black

Once the project has compiled, Eclipse should automatically copy the generated binary it over to the Beaglebone in the `~/` folder.
If the project is not copied automatically:
* open a terminal window and `cd` to the directory where the binary was compiled. For example, if you installed Bela in your home directory: `cd ~/Bela/Release`
* Copy the Bela executable to the BeagleBone Black using `scp`:
```
scp Bela root@192.168.7.2:EclipseBela
```

## Selecting different Bela examples within the Eclipse project

The Eclipse project contains several examples within the `examples` directory. User-generated projects can be stored anywhere, as long as each project is in a stand-alone folder. Follow these steps to choose which project to compile:

* Only one of the folders containing a project should be enabled at a time. This one will be in solid black text; the remainder will be grey.
* Right-click on the folder which is currently enabled (solid black). Choose _Resource Configurations -> Exclude from Build..._
* Click _Select All_ to disable the code in this folder. Click _OK_.
* Now right-click on the folder which you want to enable. Choose _Resource Configurations -> Exclude from Build..._
* Click _Deselect All_ to enable the code in this folder. Click _OK_.

## Creating a new executable within the Bela project

Duplicate one of the existing project folders using the following steps:

* Right-click the project folder you want to duplicate and select _Copy_.
* Right-click on the `projects` folder and select _Paste_. It will ask you to type in a new name.
* Follow the steps above (_Resource Configurations_) to enable compiling this new project rather than any of the others.