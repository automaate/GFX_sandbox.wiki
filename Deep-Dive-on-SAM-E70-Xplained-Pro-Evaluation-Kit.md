# Summary

This topic describes the basic steps to create a graphics-enabled application from scratch using
[SAM E70 Xplained Pro Evaluation Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113). It starts with a blank MPLAB® project and finishes with a graphics application equivalent to aria_quickstart.

# Description

The instructions in this tutorial assume that you have already installed following software:

* [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide) v5.15 or later
* [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers) v2.20 or later
* [MPLAB® Harmony 3 Configurator](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)

The instructions also assume that you have acquired following hardware:

* [SAM E70 Xplained Ultra board (DM320113)](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113) 
* [High-Performance 4.3" WQVGA Display Module (AC320005-4)](https://www.microchip.com/Developmenttools/ProductDetails/AC320005-4). 
    
    Note: This display is the same display as included with the MEB 2 (DM320005-5), which can be used for this 
          application.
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

![](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_hardware_connection.png)
 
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

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_new_project_dialog2.PNG)

3. **Project Settings.**  
* The **Location:** field is set by default, it is not recommended to change this setting for this tutorial.
* Set **Folder:** field to `sam_e70`. This will be the name of the MPLAB X project folder configured for SAM E70. 
* Set **Name:** field to `new_app`. This will be the name of your application displayed in MPLAB X. 
* Click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_new_project_dialog3.PNG)

4. **Configuration Settings.** 
* Set **Name:** field to `sam_e70`. This will create a sam_e70 folder for configuration settings.
* Select for **Device Family:** drop down, `ATSAM`. 
* Select for **Device Filter:** `same70`. This optional step helps narrow the possible device target selections to only this family.
* Select for **Target Device:** drop down, `ATSAME70Q21B`. 
* Click **Finish**.

![Note](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) The selection of Target Device `ATSAME70Q21B` is required. The device name will enable the listing of the supported BSP specific for this board later in this tutorial. Using a different device may not give any selections for the BSP.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_new_project_dialog4.PNG)

* When **Finish** is clicked, the following message may be displayed while the configuration database setup dialog is loaded.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.PNG)

5. **Configuration Database Setup.** 
* Select the following packages to load into the project:  `gfx`, `core`, and `bsp`.
* Deselect all other packages.
* Click **Launch**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_config_db_setup.PNG)

When Launch is complete, the Project Graph will display the following default components:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_default_pg.png)

6. **Harmony Core Setup** 

Because this is a Harmony based application, you will need to use the Harmony Core Service Component. Under Available Components, **expand** Harmony and **click** Core. When prompted to activate FreeRTOS, **click** No.

7. **GFX Core Setup** 

Because this is a GFX enabled application, you will need to use the GFX Core Component. Under Available Components, **expand** Graphics and **click** GFX Core.

GFX Core requires a display driver. Under Available Components, **expand** Graphics/Driver and **click** LCC. When displayed, right click the Display Driver red diamond icon. Using Satisfiers, **select** LCC.

GFX Core requires a graphics library. Under Available Components, **expand** Graphics/Middleware and **click** Aria. When displayed, right click the Display Driver red diamond icon. Using Satisfiers, **select** GFX Core.

8. **LCC Setup** 

Because LCC display driver send data to the display module, you will need to setup communications viathe static memory controller (SMC). Under Available Components, **expand** Peripherals and **double click** SMC. When displayed, right click the SMC_CS red diamond icon. Using Satisfiers, **select** SMC.

When GFX Core and LCC setup is complete, the Project Graph will display the following components and connectors:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_gfx_core_pg.png)

9. **MaXTouch Setup** 

This is a touch enabled application. You will need to use the MaXTouch Controller. Under Available Components, **expand** Input/Touch and **double click** MaXTouch Controller. MaXTouch component will need an I2C driver, and the I2C driver will need the TWIHSO peripheral. Setup the Satisfiers for each.

Let the Aria Graphics Library know that events are enabled. In the Project Graph, **select** Aria Component, under its Configuration options, under Code Generator Options, select "Enable Input Event Interface"

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_events_pg.png)

When MaXTouch setup is complete, the Project Graph will display the following components and connectors:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_final_pg.png)

10. **Pin Settings** 

Using the SAM E70 schematic, the following PINs are required for successful hardware communication. Note: the drv_maxtouch and drv_gfx_lcc drivers require specific names for its pins. If you do not have the correct pin names a compiler error will display the name expected.

 ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_schematic.png)

The final pin settings are as follows:

 ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_twi_pins.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_ice_pins.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_touch_pins.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_display_pins.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_e70_rgb_pins.png)


11. **Generate Compile** 

