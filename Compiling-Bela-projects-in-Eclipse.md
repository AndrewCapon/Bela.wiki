**NOTE: the instructions below are a work in progress and should not be used.**
**Please refer to this [forum post](https://forum.bela.io/d/251-trying-to-compile-bela-projects-in-eclipse-not-working/9) for further help until this page gets fixed.**
**Contributions back to this page are welcome: any GitHub user can edit the wiki.**

# Compiling Bela projects in Eclipse

All the following commands need to be run from your Linux or OS X machine from a terminal.

Bela needs to be connected, turned on and accessible over the network on 192.168.7.2. 

Note: If your Bela is using a different IP address you need to change any commands that connect to Bela, you will also need to change the SyncBelaSysroot.sh script and any IP address settings in Eclipse.



## Prerequisites

You need Eclipse IDE for C/C++ installed on the Host. 

This setup is all tested on Eclipse Oxygen 3a.

You can install this from here : http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/oxygen3a



## Prepare Bela

First you need to create a couple of directories on the Bela, these are where our executables will be copied to and executed from.

```
ssh root@192.168.7.2 mkdir -p BelaRemote/Debug
ssh root@192.168.7.2 mkdir -p BelaRemote/Release
```



## Install Cross Compiler

Next we need to install the cross compiler on the host:

### For Linux:

```
mkdir /usr/local/linaro
sudo chmod 777 /usr/local/linaro/
cd /usr/local/linaro
wget https://releases.linaro.org/components/toolchain/binaries/6.3-2017.02/arm-linux-gnueabihf/gcc-linaro-6.3.1-2017.02-x86_64_arm-linux-gnueabihf.tar.xz
tar xf gcc-linaro-6.3.1-2017.02-x86_64_arm-linux-gnueabihf.tar.xz
mv gcc-linaro-6.3.1-2017.02-x86_64_arm-linux-gnueabihf arm-bela-linux-gnueabihf
rm -r gcc-linaro-6.3.1-2017.02-x86_64_arm-linux-gnueabihf.tar.xz
```

### For OS X:

```
mkdir /usr/local/linaro
sudo chmod 777 /usr/local/linaro/
cd /usr/local/linaro
wget <link>arm-bela-linux-gnueabihf.zip
unzip arm-bela-linux-gnueabihf.zip
rm arm-bela-linux-gnueabihf.zip
```

## Get Bela Code

```
mkdir <your working directory>
cd <your working directory>
git clone https://github.com/AndrewCapon/Bela.git
cd Bela
git checkout dev-modular
```


## Create Bela Sysroot

Next we need to create a minimum sysroot on the host that will contain the includes and libraries we need to build, this will be stored in /usr/local/linaro/BelaSysroot.

There is a script to sync these files from the Bela:

```
wget https://raw.githubusercontent.com/AndrewCapon/OSXBelaCrossCompiler/master/SyncBelaSysroot.sh
chmod +x SyncBelaSysroot.sh
./SyncBelaSysroot.sh
```








## Setup Eclipse

Eclipse doesn’t let us save remote debug settings in the project, only in the workspace, unfortunately workspaces containing projects are not designed to be easily shareable as they only support absolute paths for files.

After these setup steps are completed you will be able to do the following from within Eclipse:

* Copy files between Bela and your Host
* Use a SSH shell to the Bela
* Build Debug and Release builds
* Run Debug and Release Builds on Bela
* Debug Debug and Release Builds on Bela

Please follow the following steps to setup Eclipse:

### Import the Bela project



Select menu **File->Import**

In the Import dialog expand **General** and choose **Existing Projects into Workspace**

Click the **Browse** button to the right of **Select root directory** and then browse to the Bela folder in your working folder.

Bela should appear in Projects box.

Click **Finish**

The project will be imported and indexed, you can see the progress in the bottom right corner of the eclipse window.


### Build Debug and Release Versions

Right click the Bela project in the Project Explorer to get menu then choose Build Configurations->Build All


### Set up Remote System Explorer

Select menu **Window->Perspective->Open Perspective->Other**

Double click **Remote System Explorer**

Right click **Local** in Remote Systems to get menu then choose **New->Connection**

Choose **SSH Only** then click **Next>**

Set **Host name** to ``192.168.7.2``

Set **Connection Name** to: ``Bela``

Click **Finish**

Right click **Bela** in the **Remote System** view on the left to open menu then choose **Properties**

Set **Default User ID** to ``root``. _For some reason you have to press the little back arrow to the left of the username to be able to change it._

Click **Apply and Close**

You should now be able to expand **My Home** or **Root** to see your files on the Bela, you can use this view to copy files between the host machine and Bela.

You should also be able to right click on **Ssh Shells** to bring up the menu and choose **Launch Shell** to open up a shell in Eclipse.


### Set up Debug

Go back to the **C++ Perspective using** the little button top right or **Window->Perspective->Open Perspective->other** and then double click **C/C++**

Right click the Bela project in the Project Explorer to get menu then choose **Debug As->Debug Configurations**

Double click **C/C++ Remote Application**

Set the following fields on the **Main** tab:

[[/Images/ECLIPSE/DebugMain.png]]

**C/C++ Application** ``Debug/Bela``

**Build Configuration** ``Debug``

**Remote Absolute File Path for C/C++ Application** ``/root/BelaRemote/Debug/Bela``

**Commands to execute before application** ``make --makefile=/root/Bela/Makefile stop``

Now click the **New…** button to the right of **Connection** and set up like this:

[[/Images/ECLIPSE/EditConnection.png]]

Set **Connection type** to ``SSH`` and click **OK**

Set the following fields:

**Connection Name** ``Bela``

**Host** ``192.168.7.2``

**User** ``root``

Click on **password based authentication** to select it.

Click **Finish**



***


Set the following fields on the **Debugger** tab:

[[/Images/ECLIPSE/DebugDebugger.png]]

**Gdb Debugger** ``/usr/local/linaro/arm-bela-linux-gnueabihf/bin/arm-linux-gnueabihf-gdb``

Enable **Non-Stop mode**

Enable **Force thread list update on suspend**


***


Set the following fields on the **Common** tab:

[[/Images/ECLIPSE/DebugCommon.png]]

In "Display in favourites menu" click the tick box next to both debug and release then click on "apply" then on "Close".




### Set up release

Right click the Bela project in the Project Explorer to get menu then choose “Run As->Run Configurations”

Right click on "Bela Debug" to get the menu and then choose Duplicate:

Set the fields to:

Name: Bela Release

C/C++ Application: Release/Bela

Build Configuration: Release

Remote Absolute File Path for C/C++ Application: /root/BelaRemote/Release/Bela

Click on "apply" then on "Close".


### Setup Eclipse preferences

Run/Debug->Launching make sure "Terminate and Relaunch while launching) at the bottom is ticked.




You will now be able to run and debug both Release and Debug builds using the toolbar icons at the top, if you pull them down you will see the "Bela Debug" and "Bela Release" options.





### Test Image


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