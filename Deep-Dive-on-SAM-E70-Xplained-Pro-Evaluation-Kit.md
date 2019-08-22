# Summary

This tutorial describes the basic steps to create a MPLAB® Harmony  Graphics Suite application without using a Board Support Package (BSP) or Graphics Template. 

# Description

This tutorial describes the basic steps to create a MPLAB® Harmony  Graphics Suite application without using a Board Support Package (BSP) or Graphics Template.  The tutorial uses the [SAM E70 Xplained Ultra Evaluation Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113). It starts with a new MPLAB® Harmony project and finishes with a graphics application equivalent to aria_quickstart.

The instructions in this tutorial assume that you have already installed following software:

* [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide) v5.15 or later
* [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers) v2.20 or later
* [MPLAB® Harmony 3 Configurator](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)

The instructions also assume that you have acquired following hardware:

* [SAM E70 Xplained Ultra Evaluation Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113) 
* Display Module (choose one)
    *   [High-Performance 4.3" WQVGA Display Module (AC320005-4)](https://www.microchip.com/Developmenttools/ProductDetails/AC320005-4). 
    *   [Display Module from MEB II](https://www.microchip.com/Developmenttools/ProductDetails/DM320005-2). 
* Standard USB A to micro-B cable.

# Getting Started

To get started with this tutorial, you should:
1. Install MHC.
2. Configure hardware.
3. Run MPLABX.

## Install MHC
To install MHC, follow the [Harmony V3 MHC installation guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki). Upon completion, proceed to **Configure Hardware** steps below.

## Configure Hardware

SAM E70 Xplained Ultra board configuration is simply a board to PC connection using a standard USB A to micro-B cable. The connection provides power and debug communication. The connection is illustrated in the image below: 

![](https://github.com/automaate/GFX_sandbox/blob/master/images/deep_dive_e70_connect.png)
 
### Configure the 4.3” WQVGA Display 
* Disconnect the ribbon cable that connects the display to the interposer board.  The board is for the MEB 2 only, and not used on the SAM E70 Xplained Ultra kit.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_e70_display_back.png)

* Release the ribbon cable from the interposer board. 
* Release the black clamp on the E70’s J2 connector and turn the display over. 
* Insert the ribbon cable into J2 and close the clamp.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_e70_ribbon_cable.png)

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) The board and display are powered by a Micro B – USB A cable from PC to the “Debug USB” port on the E70 board.

## Run MPLABX

* **Launch the MPLAB X IDE**. 
    * From the File pull-down menu, select **New Project**. This will display the New Project dialog window. 
    * Proceed to **Creating New Project Tutorial Steps**

# Creating New Project Tutorial Steps

1. **Choose Project.**

* In Categories: window, Click **Microchip Embedded**
* In Projects window, Click **32-bit MPLAB Harmony Project**
* Click **Next**. 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_new_project_dialog.PNG)

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) If **32-bit MPLAB Harmony Project** is not visible repeat software installation steps **Install MHC** above.

2. **Framework Selection.** 
* Set **Framework Path:** to your Harmony v3 root installation directory. This path is not set by default. You must enter the path used at installation. 
* Select **Convert to Relative Path for Configuration**
* Click **Next**.

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) The Launch Framework Downloader button is used to download or configure a local framework. Because you have already installed H3, this button click is not required.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_manageframework.png)

3. **Project Settings.**  
* set **Location:** field to `deep-dive`. This will create a directory for your deep-dive application.
* Set **Folder:** field to `sam_e70`. This will be the name of the MPLAB X project folder configured for SAM E70. 
* Set **Name:** field to `app-deep-dive`. This will be the name of your application displayed in MPLAB X. 
* Click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_namelocation.png)

4. **Configuration Settings.** 
* Set **Name:** field to `sam_e70`. This will create a sam_e70 folder for configuration settings.
* Select for **Device Family:** drop down, `ATSAM`. 
* Select for **Device Filter:** `same70`. This optional step helps narrow the possible device target selections to only this family.
* Select for **Target Device:** drop down, `ATSAME70Q21B`. 
* Click **Finish**.

![Note](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) The selection of Target Device `ATSAME70Q21B` is required. The device name will enable the listing of the supported BSP specific for this board later in this tutorial. Using a different device may not give any selections for the BSP.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_configsettings.png)

* When **Finish** is clicked, the following message may be displayed while the configuration database setup dialog is loaded.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.PNG)

5. **Configuration Database Setup.** 
* Select the following packages to load into the project:  `gfx`, `core`, and `bsp`.
* Deselect all other packages.
* Click **Launch**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_confdbsetup.png)

When Launch is complete, the Project Graph will display the following default components:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_default_pg.png)

6. **Make Harmony Core Connections** 

Because this is a Harmony based application, you will need to use the Harmony Core Service Component. Under Available Components, **expand** Harmony and **click** Core. When prompted to activate FreeRTOS, **click** No. You will also need the Time System Service.  

A Harmony component will list its Current Consumers and Available Consumers when a right click occurs on the its circle icons. Now right click the Core Service icon on Harmony Core Service component, select Available Consumers, then select TIME. Next, click the TMR icon on TIME System Service component, then select TC0.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_selectime.png)

On completion, your Project Graph window should look at the following image:

7. **Make Graphics Connections** 

Because this is a GFX enabled application, you will need to select a graphics library. For this tutorial, we will use Aria. Under Available Components, **expand** Graphics>Middleware>Aria and **double click** Aria.

Right click the GFX HAL icon on Aria component, select Satisfiers , then select GFX Core.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_gfx_hal_satis.png)

Right click the Display Driver diamond icon on the GFX Core component, select Satisfiers , then select LCC.

Right click the SMC_CS diamond diamond icon on the LCC component, select Satisfiers , then select a SMC_CS0.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_aria_project.png)

9. **Make Touch Connections** 

This is a touch enabled application. You will need to use the MaXTouch Controller. Under Available Components, **expand** Input/Touch and **double click** MaXTouch Controller. MaXTouch component will need an I2C driver, and the I2C driver will need the TWIHSO peripheral. Setup the Satisfiers for each.

Right click the Input System Service icon on MaxTouch Controller component, select Satisfiers , then select Input System Service.

Right click the DRV_I2C icon on maXTouch Controller component, select I2C. Then right click I2C icon on I2C component and select TWIHSO.

Right click touch panel on maXTouch Controller component, select PDA TM4301B.

If the display needs to be configured, then you will need to launch Display Manager.  For this tutorial, Display Managing is not required. See Getting started with Display Manager for more information.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_launch_displaymanager.png)

Right click the Graphics Display icon on PDA TM4301B component, select GFX Core.

You will need to tell Aria that touch is to be enabled. Select Aria, and click Configuration Options. Expand Code Generator Options and select "Enable Input Event Interface?"

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_aria_enabletouch.png)

The final Project Graphics should is illustrated below:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_gfx_core_pg.png)

10. **Pin Settings** 

Using the SAM E70 schematic obtained from the users guide, the following PINs are required for successful hardware communication. Note: the drv_maxtouch and drv_gfx_lcc drivers require specific names for its pins. If you do not have the correct pin names a compiler output will display an error along with the expected name.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_schematic.png)

The final pin settings are as follows:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_twi_pins.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_ice_pins.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_touch_pins.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_display_pins.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_rgb_pins.png)

11. **Create a UI design using the new project wizard** 

* When MHGC’s Welcome Dialog is displayed. Click the **Create a new project using the new project wizard** button.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_gc_newproject.png)

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) If the Welcome Dialog does not appear, it is because it had been disabled previously.  The Welcome Dialog can be re-enabled by using MHGC’s File > Settings > General menu:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Reenable%20Welcome%20Dialog.png)

* In the MPLAB Harmony Graphics Composer (MHGC) screen use the left-most icon to create a new graphics design.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Create%20New%20Design.png)

12. In the New Project Wizard, for the **Color Mode** step, 
* Select `RGB_565` 
* Click **NEXT**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_color_mode.png)

13. For the **Memory Size** step, accept the default Flash Memory Size and click **NEXT**. It is not recommended to change this setting for this tutorial.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_memory_size.png)

14. For the **Project Type** step, chose the second option **create a new project using a basic template** and click **NEXT**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20New%20Project%20Wizard%20New%20Project%20Type.png)

15. **Generate Compile** 

Generate the application’s code for the first time. Select the **Generate Code** button of MHC’s window:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Generate%20Code.png)

Save the project’s configuration. Enter for **File name:** `sam_e70`.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_save_database.PNG)

Select `USER_ALL` as the Merge Strategy : 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Generate%20Project%20USER_ALL.png)

Click Generate: 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Click%20Generate.png)

Now the project’s initial software has been configured.

**NOTE**: Here is a brief explanation of the different merge strategies that are available:
* **ALL**: The user will be prompted with a merge window for all generated files. This includes files that have no user modifications but are changed because of changes in MHC configuration or component updates. (This choice is always the safest.)
* **USER_ALL**: The user will always be prompted with a merge window for all generated files that contain user modifications.
* **USER_RECENT**: The user will be prompted with a merge window for all generated files that contain recent user modifications.
* **OVERWRITE**: All generated file content will be replaced by the contents of this generate operation. All user changes will be overwritten.


A compilation error could occur if a pin name is undefined. 
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_undefined_pin.png) 


16. **Program and Run**

**Project Properties dialog.**  Right mouse click on the project’s name and bring up the Project Properties dialog

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Modify%20Project%20Properties.png)

* Under **Hardware Tool**, select `EDBG`. 
* Under **Compiler Toolchain**, select XC32 compiler `V2.20`. 
* Click OK.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Project%20Properties%20Mod2.png)

17. Select **Run Main Project**. This button will build, program, and run the application.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Run%20Main%20Project.png)

18. The following image should appear on the display:

The demonstration will display the following UI:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_running.png) 