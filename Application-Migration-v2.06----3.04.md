# Summary
This topic guide is to help migrate the graphics application configuration pic32mz_ef_sk_meb2 from MPLAB Harmony v2.06 to MPLAB Harmony v3.04.

# Description
Customers typically motivated to take advantage of functionality that is new in MPLAB Harmony Graphics Suite.  MPLAB Harmony Graphics Suite is continually improving. Making changes to your app for a new version of the MPLAB Harmony Graphics Suite is typically referred to as migration. If you created your app using an earlier version of the MPLAB Harmony Graphics Suite, you can generally upgrade to the latest version MPLAB Harmony Graphics Suite.

Migration supports
* New technology adoption
* Better Device Support
* Faster Development
* Improved Runtime Performance

Note: some changes in the MPLAB Harmony Graphics Suite require changes to your code. 


## Hardware Requirements and Setup
The steps in this tutorial are designed to use the PIC32MZ EF Starter Kit
and the Multimedia Expansion Board II (MEB-II). This section gives a brief description
of those development boards and how to set them up for use with this topic.

### Requirements
* PIC32MZ DA Starter Kit - The PIC32MZ DA Starter Kit has a 200MHz PIC32MZ2048EFH144 microcontroller
* Multimedia Expansion Board II (MEB-II)

### Hardware Setup
* Set Jumper J9 on MEB-II board. Make sure (J9) jump-er is closed.
* Plug the PIC32MZ DA Starter kit onto the 168-pin Hirose connector
* Connect the power supply to the 9V-15V DC connector
* Connect the Real ICE

## Software Requirements and Setup
* MPLAB X IDE -  Ensure the MPLAB X
IDE version v5.20 or higher is used
* MPLAB Harmony Configurator (MHC) plug-in. MPLAB Harmony Configurator (MHC) is a MPLAB X IDE plug-in. This plug-in is menudriven graphical user interface which makes the use of Harmony framework much easier.
* MPLAB Harmony - MPLAB Harmony is a flexible, abstracted, fully integratedfirmware development platform for PIC32

## Migration Steps
#### Upgrade aria_quickstart v2.06 project to the current version

* In MPLABX IDE, Open Project:
> C:\Harmony\v2_061\apps\gfx\aria_quickstart\firmware\aria_quickstart.X

* When prompted to upgrade the project, select Yes

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/migration_upgrade_project.png)

* Under Projects, righ click and remove the following Project Folders: app, framework, third_party, and plib Libraries
* Using project properties, delete all include file paths
* Under nbproject folder, delete the private folder, Makefile* and Package* files
* Create config/pic32mz_ef_mk_meb2 folder under aria_quickstart/firmware/src/
* Copy harmony.prj file from  Harmony3/gfx/apps/aria_quickstart/firmware/src/config/lcc_rgb565_mxt to config/pic32mz_ef_mk_meb2. If you do not have a harmony.prj use the following template:
* replace lcc_rgb565_mxt with pic32mz_ef_mk_meb2
* Create a backup of app.h and app.c, if necessary

### Launch and Configure
* Launch MHC. You will need to reconfigure the Harmony paths
* Using the MPLAB Harmony Launcher, select Reconfigure Paths button to point v2.06 aria_quickstart to Harmony v3.4. Select MPLAB Harmony Project Path
* The following message will be displayed
* The Configuration Database Setup panel will be displayed, select Launch
* Under Available Components select PIC32MZ EF Starter Kit BSP
* Under Available Components, Templates select Aria Graphics w/PDA TM4301B Display
* No need to select RTOS

### Generate Harmony 3 files

* Set aria_quickstart as Main Application
* Generate application files

### Build and Run Project on hardware


## Opening project with new MPLAB X version

> This will upgrade the project to the current project version
> Would you like to continue?
> If you choose Yes, the project will be upgraded to the current version and the project can no longer be opened with the earlier version of the IDE.


## Loading MPLAB Harmony 3 Configurator Errors

> MPLAB Harmony configurator could not find required files in this project configuration
>
> This project configuration may not have been created with the MPLAB Harmony Configurator New Project Wizard or it has been incorrectly modified in some way.

> MPLAB HArmony Launcher
>
> Active Project Information:
> Launch is greyed out

Need to *Reconfigure Paths*, and then select MPLAB Harmony Project Path


## Migration resources

Review the following before you migrate your app from earlier versions of the MPLAB Harmony Graphics Suite 2.06:

* See Versions and Dependencies to understand the MPLAB Harmony version underlying each version of the MPLAB Harmony Graphics and to review guidelines for targeting your apps successfully.

* Review Application Compatibility to find out about runtime and retargeting changes that might affect your app and how to handle them.

* Review What's Obsolete or Deprecated in the suite to determine any types or members in your code that have been made obsolete, and the recommended alternatives.

* See What's New for descriptions of new features that you may want to add to your app.

