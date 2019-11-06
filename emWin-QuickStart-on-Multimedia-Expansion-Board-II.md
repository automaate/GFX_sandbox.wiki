# Summary

This topic describes the basic steps to create a graphics-enabled application from scratch using
[Multimedia Expansion Board II](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320005-5). It starts with a new MPLAB® project and finishes with a graphics application equivalent to emwin_quickstart.

# Description

The emWin quickstart guide will use the GUIBuilder designer instead of the Aria graphics composer designer.  GUIBuilder creates a layout from emWin widgets and generates a “resource array” into one or more .C files.

The instructions in this tutorial assume that you have already installed following software:

* [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide) v5.15 or later
* [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers) v2.20 or later
* [MPLAB® Harmony 3 Configurator](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)

The instructions also assume that you have acquired following hardware:

* [Multimedia Expansion Board II](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320005-5) 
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

On the MEB II, the EBIWE and LCD_PCLK (J9) must be jumpered to use the internal SRAM for graphics frame buffer. The J9 jumper is located on the bottom of the MEB II board, beneath where the starter kit is plugged into the board. Refer to the following figure for the exact location.


![](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_j9right.png)
 
Connect the PIC32MZ EF Starter Kit to the MEB II board 

![](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_under.png)

### Configure the 4.3” WQVGA Display 
* Disconnect the ribbon cable that connects the display to the interposer board.  The board is for the MEB 2 only, and not used on the SAM E70 Xplained Ultra kit.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_e70_display_back.png)

* Release the ribbon cable from the interposer board. 
* Release the black clamp on the E70’s J2 connector and turn the display over. 
* Insert the ribbon cable into J2 and close the clamp.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_e70_ribbon_cable.png)

![Important](images/Important%20Star.png) The board and display are powered by a Micro B – USB A cable from PC to the “Debug USB” port on the E70 board.

## Run MPLABX

* **Launch the MPLAB X IDE**. 
    * From the File pull-down menu, select **New Project**. This will display the New Project dialog window. 
    * Proceed to **Creating New Project Tutorial Steps**

# Creating New Project Tutorial Steps

**Choose Project.**

* In Categories: window, Click **Microchip Embedded**
* In Projects window, Click **32-bit MPLAB Harmony Project**
* Click **Next**. 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_chooseproject.png)

![Important](images/Important%20Star.png) If **32-bit MPLAB Harmony Project** is not visible repeat software installation steps **Install MHC** above.

**Framework Selection.** 
* Set **Framework Path:** to your Harmony v3 root installation directory. This path is not set by default. You must enter the path used at installation. 
* Select **Convert to Relative Path for Configuration**
* Click **Next**.

![Important](images/Important%20Star.png) The Launch Framework Downloader button is used to download or configure a local framework. Because you have already installed H3, this button click is not required.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_manageframework.png)

**Project Settings.**  
* The **Location:** field is set by default, it is not recommended to change this setting for this tutorial.
* Set **Folder:** field to `pic32mzef_mebii`. This will be the name of the MPLAB X project folder configured for SAM E70. 
* Set **Name:** field to `my_quickstart`. This will be the name of your application displayed in MPLAB X. 
* Click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii.png)

**Configuration Settings.** 
* Set **Name:** field to `mzef_mebii`. This will create a mzef_mebii folder for configuration settings.
* Select for **Device Family:** drop down, `PIC32MZ`. 
* Select for **Device Filter:** `2048`. This optional step helps narrow the possible device target selections to only this family.
* Select for **Target Device:** drop down, `PIC32MZ2048EFM144`. 
* Click **Finish**.

![Note](images/Important%20Star.png) The selection of Target Device `ATSAME70Q21B` is required. The device name will enable the listing of the supported BSP specific for this board later in this tutorial. Using a different device may not give any selections for the BSP.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_confsettings.png)
)

* When **Finish** is clicked, the following message may be displayed while the configuration database setup dialog is loaded.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.png)

**Configuration Database Setup.** 
* Select the following packages to load into the project:  `gfx`, `core`, and `bsp`.
* Deselect all other packages.
* Click **Launch**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_confdbsetup.png)

* **Launching MPLAB Harmony Configurator**. The following message will be displayed while the project is loaded into MPLAB X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.png)

* **Initial Project Graph**. The following will be displayed after project is loaded into MPLAB X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_mzcu_pg1.png)

**Available Components BSP.**  
* Expand **Board Support Packages (BSPs)**. 
* Double-click **PIC32MZ EF Starter Kit BSP** component.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_bsp.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_pg2.png)

**Available Components Template.** 
* Expand **Graphics/Templates**. 
* Double-click the **Aria Graphics w/ PDA TM4301B Display** template component. 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_available_components2.png)

* Several dialogs will be displayed during the process. When prompted to:
   * "...activate these components?", select Yes. 
   * "...automatically make these connections?", select Yes. 
   * "...deactivate these components?", select Yes.

* **Deactivate**. This emWin solution leverage much of the Aria hal, but not the Aria library. Remove Aria library from the Project Graph.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_rmaria.png)

* **Deactivate**. This emWin solution leverage much of the Aria hal, but not the Aria library. Remove Aria library from the Project Graph.

* **Activate**. Add Aria Graphics Library to the Project Graph.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_addemwin.png)

* **Project Graph**. The following will be displayed after all components are loaded into MPLAB X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_pg3.png)

**GUIBuilder**

Copy the `emwin_gui` folder, `app.c` and `app.h` file from the `gfx/apps/emwin_quickstart` folder under your MPLAB Harmony release distribution. These files are required to render the appropriate UI screens.

Select **Run Main Project**. This button will build, program, and run the application.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Run%20Main%20Project.png)

**UI Display**

The following image should appear on the display:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_home.png)

Next Steps
* Learn how to add events to the project: [Adding Event to a Graphics Application ](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Adding-Event-to-a-Graphics-Application)