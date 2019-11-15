# About this guide

[Send Feedback](https://github.com/automaate/GFX_sandbox/issues)

# Summary

This guide describes the basic steps to create a graphics-enabled application using the
[Curiosity PIC32MZEF Development Board](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320104). In this guide, you will build a simple application that displays an image and touch button. It starts with the creation of a new MPLAB® project and finishes with a graphics application equivalent to aria_quickstart.

The demonstration will render the following image on the display:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Final%20Display.png)

<details><summary>Who should use this guide</summary>
<p>

This guide is intended for developers who are building applications a custom SAME70 board similar to or the same as the [Curiosity PIC32MZEF Development Board](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320104) and the [ WQVGA Display Module (AC320005-4)](https://www.microchip.com/Developmenttools/ProductDetails/AC320005-4). 

</p>
</details>


<details><summary>What this guide contains</summary>
<p>

</p>
</details>

<details><summary>Materials you will need</summary>
<p>

## Documentation

|Documentation|Description|
|----|----|
|[SAM E70 Xplained Ultra Evaluation Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113) | User Guide with Schematics|


## Hardware 

|Hardware|Description|
|----|----|
| [Curiosity PIC32MZEF Development Board](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320104)|Development Board |
| [ WQVGA Display Module (AC320005-4)](https://www.microchip.com/Developmenttools/ProductDetails/AC320005-4). | High-Performance 4.3" WQVGA Display Module |
| [WQVGA Display Module from MEB II](https://www.microchip.com/Developmenttools/ProductDetails/DM320005-2) |  Alternative High-Performance 4.3" WQVGA Display Module if an MEB-II board is available |
| Standard USB A to micro-B cable| PC debugging connector. |

> **_NOTE:_** The Curiosity PIC32MZEF Development Board includes an on-board Embedded Debugger (EDBG), which requires no additional hardware to get started. For programming/debugging, the EDBG connects to the host PC through the USB micro-B connector on the Curiosity PIC32MZEF Development Board.

<details><summary>Hardware Setup</summary>
<p>

Curiosity PIC32MZEF Development Board is connected to the display using the display ribbon cable. Programming is a board to PC link using a standard USB A to micro-B cable. The connection, illustrated below, provides power and debug communication.

![](https://github.com/automaate/GFX_sandbox/blob/master/images/deep_dive_e70_connect.png)
 
If your WQVGA display cable is connected to a interposer board, following these steps:

* Disconnect the ribbon cable that connects the display to the interposer board.  The board is for the MEB 2 only, and not used with the Curiosity PIC32MZEF Development Board.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_e70_display_back.png)

* Release the ribbon cable from the interposer board. 
* Release the black clamp on the PIC32MZEF’s J2 connector and turn the display over. 
* Insert the ribbon cable into J2 and close the clamp.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_e70_ribbon_cable.png)

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) The board and display are powered by a Micro B – USB A cable from PC to the “USB Debug” port on the Curiosity PIC32MZEF Development Board.
</p>
</details>

## Software

|Software|Description|Install|
|----|----|----|
| [MPLAB® X Integrated Development Environment](https://www.microchip.com/mplab/mplab-x-ide)| v5.15 or later| [Install MPLAB IDE](https://microchipdeveloper.com/install:mplabx) |
| [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers) | v2.20 or later | [Install Compiler](https://microchipdeveloper.com/install:xc32)|
| [MPLAB® Harmony 3](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)| v3.5 or later | [Install Harmony v3](https://microchipdeveloper.com/harmony3:mhc-overview#install)|


> **_NOTE:_** This project has been verified to work with the following versions of software tools:
MPLAB X IDE v5.20, MPLAB XC32 Compiler v2.20, MPLAB Harmony v3.5.0

> **_NOTE:_** Because we regularly update our tools, occasionally you may discover an issue while using the newer versions. If you suspect that to be the case, we recommend that you use the same versions that the project was tested with.

</p>
</details>

# QuickStart steps

## Create a new MPLAB Harmony v3 project

1. Select **File > New Project** from the main IDE menu.

2. In the **Categories** pane of the **New Project** dialog, select **Microchip Embedded**. In the **Projects** pane, select **32-bit MPLAB Harmony 3 Project**, then click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/project_creation_setup.png)

> **_NOTE:_** If “32-Bit MPLAB Harmony 3 Project” is not displayed, [install MHC](https://microchipdeveloper.com/harmony3:mhc-overview#install).

3. In the **Framework Path** edit box, browse to the folder you downloaded the framework to. If you haven't done this, or want to download it to a different folder, click the **Launch Framework Downloader** button, then click **Next**.

> **_NOTE:_**  For more information on the framework downloader, see the, [Download MPLAB Harmony Framework](https://microchipdeveloper.com/harmony3:mhc-overview#download) section of the "MPLAB® Harmony Configurator Overview" page.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/project_path_setup.png)

4. In the **Project Settings** window, apply the following settings:

    * **Location**: Indicates the path to the root folder of the new project. All project files will be placed inside this folder. The project location can be any valid path, for example: C:\microchip\harmony\v3.
    * **Folder**: Indicates the name of the MPLABX .X folder. Enter “**pic32_mzef**” to create a **pic32_mzef.X** folder.

> **_NOTE:_** This must be a valid directory name for your operating system.

    * **Name**: Enter the project’s logical name as “**my_board**”. This is the name that will be shown from within the MPLAB X IDE.

> **_NOTE:_**  The Path box is read-only. It will update as you make changes to the other entries.

    * Click Next to proceed to Configuration Settings.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_newprj3.png)

5. Follow the steps below to set the project’s Configuration Settings.

    * **Name**: Enter the configuration name as “pic32_mzef”.
    * **Target Device**: Select “**PIC32MZ2048EFM144**” as the target device.

> **_NOTE:_** You can select the Device Family or enter a partial device name to filter the list in Target Device in order to make it easier to locate the desired device.

    * After selecting the target device, click **Finish** to launch the MHC.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_newprj4.png)

> **_NOTE:_** The New Project Wizard opens a Configuration Database Setup window to allow you to review the packages that will be used by the current project.

6. While the MHC tool launches, it will ask for the packages to be loaded. In the **Load** checkboxes list, select the **gfx**, **core**, and **bsp** packages and unselect all other packages.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_launch_step.png)

Click **Launch** to launch the MHC Configurator tool with the selected packages.

* **Launching MPLAB Harmony Configurator**. The following message will be displayed while the project is loaded into MPLAB X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.PNG)

7. The MHC plugin’s main window for the project will be displayed. This is the initial project graph.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_initial_project_graph.png)

8. Before proceeding, set up the compiler toolchain. Click on the **Projects** tab on the top left pane. Right click on the project name **my_board** and go to **Properties**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/project_view.png)

Make sure that XC32 (v2.20) is selected as the Compiler Toolchain for XC32. Click on **Apply** and then click on **OK**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_xc32_setup.png)

## Verify Clock Settings

1. Launch **Clock Diagram** by going to **MHC** tab in MPLABX IDE and then select **Tools > Clock Configuration**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/clock_configuration_open.png)

A new tab, Clock Diagram, is opened in the project’s main window.

2. Click on the Clock Diagram tab, scroll to the right and verify that the Processor Clock (HCLK) and Master Clock (MCK) is set to 300 MHz and 150 MHz, respectively.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_clock_configuration_setup.png)

## Configure Software

1. Because this is a Harmony based application, you will need to use the Harmony Core Service Component. 

Under the bottom left tab, **Available Components**, expand **Harmony**.
Double click or drag and drop **Core** to add the Harmony Core Service to the project graph. When prompted to activate FreeRTOS, click **No**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_coreselect.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_nortos.png)

2. You will also need the Time System Service.  

> **_NOTE:_** Harmony components lists Current Consumers and Available Consumers when a right click occurs on the circle icons. 

* On the Harmony Core Service component, right click the Core Service icon on Harmony Core Service component, select **Available Consumers**, then select **TIME**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_timeselect.png)

* On the Time System Service component, right click the TMR icon, select CORE_TIMER(core_timer).

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_time_tc0.png)


Because this is a GFX enabled application, you will need to select a graphics library. For this tutorial, we will use Aria. 

3. Under the bottom left tab, **Available Components**, expand **Graphics>Middleware**. Double click or drag and drop Aria to add the Aria graphics library to the project graph.

4. On the Aria component, right click the **GFX HAL**, select **Satisfiers**, and select **GFX Core**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_aria_gfxcore.png)

5. On the **GFX Core** component, right click the **Display Driver** icon, select **Satisfiers**, and select **LCC**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_lccselect.png)

6. On the **LCC** component, right click **SMC_CS** diamond icon, select **Satisfiers**, and select **SMC**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_smc_cs_smc.png)

7. On the **GFX Core** component, right click **Graphics Display** diamond icon, select **Satisfiers**, and select **PDA TM4301B (gfx_disp_pdatm4301b_480x272)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_4301select.png)

8. On the PDA TM4301B component, right click **Touch Panel** diamond icon, select **Consumers**, and select **MaXTouch Controller (gfx_maxtouch_controller)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_mxtselect.png)

9. On the MaXTouch Controller component, right click **DRV_I2C** diamond icon, select **Satisfiers**, and select **I2C (drv_i2c)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_i2cselect.png)

10. On the **MaXTouch Controller** component, right click **Input System Service** circle icon, select **Available Satisfiers**, and select **Input System Service (sys_input)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_sysinselect.png)

11. On the **I2C Driver** component, right click Input **I2C** diamond icon, select **Satisfiers**, and select **TWIHS0**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_i2c_twihs0.png)

On completion, your **Project Graph** window should look similar to the following image:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_final_project_view.png)

If the display needs to be configured, then you will need to launch **Display Manager**.  For this tutorial, Display Managing is not required. See Getting started with Display Manager for more information.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_launch_displaymanager.png)

## Configure Hardware

Using the Curiosity PIC32MZ EF 2.0 Development Board schematic obtained from the [user guide](http://ww1.microchip.com/downloads/en/DeviceDoc/Curiosity_PIC32MZEF2.0_Development_Board_Users_Guide_DS70005400A.pdf), the following PINs are required for successful graphics communication. Note: the drv_maxtouch and drv_gfx_lcc drivers require specific names for its pins. If you do not have the correct pin names a compiler output will display an error along with the expected name.

For appropriate pin settings, see **1.11 Graphics Connector/GFX Card Interface** Table 1-9. Graphics Pinout.

The following images communicate the Pin Description to Port Mapping needed assign the appropriate names in the Pin Settings configuration table. It is helpful that customers create create a similar table of ports for their boards.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/gfx_connection_1.png)
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/gfx_connection_2.png)
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/gfx_connection_3.png)

1. Open the Pin Configuration tabs by clicking **MHC > Tools > Pin Configuration**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/open_pin_configuration.png)

2. Select the MHC Pin Settings tab and sort the entries by Port names as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/ports_pins_setup.png)

* Scroll down to the RB6 (Pin #37) as shown below. Set **Function** to **GPIO**, set **Name** field to **GFX_DISP_INTF_PIN_BACKLIGHT**. Set **DIRECTION** to **OUT**. Set **LATCH** to **HIGH**.

* Scroll down to the RD0 (Pin #104) as shown below. Set **Function** to **GPIO**, set **Name** field to **BSP_MAXTOUCH_CHG**. Set **DIRECTION** to **IN**. Set **LATCH** to **LOW**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_pin_mxtchg.png)

* Scroll down to the RJ14 (Pin #29) as shown below. Set **Function** to **GPIO**, set **Name** field to **GFX_DISP_INF_PIN_RESET**. Set **DIRECTION** to **OUT**. Set **LATCH** to **HIGH**.

* Scroll down to the RJ14 (Pin #51) as shown below. Set **Function** to **GPIO**, set **Name** field to **GFX_DISP_INF_PIN_HSYNC**. Set **DIRECTION** to **OUT**. Set **LATCH** to **LOW**.

* Scroll down to the RK1 (Pin #52) as shown below. Set **Function** to **GPIO**, set **Name** field to **GFX_DISP_INF_PIN_VSYNC**. Set **DIRECTION** to **OUT**. Set **LATCH** to **LOW**.

* Scroll down to the RK3 (Pin #53) as shown below. Set **Function** to **GPIO**, set **Name** field to **GFX_DISP_INF_PIN_DE**. Set **DIRECTION** to **OUT**. Set **LATCH** to **LOW**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_pin_reset.png)

* Scroll to the RC3 (Pin #12) as shown below. Set **Function** to **EBIWE**

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/gfx_connection_pixelclk.png)

For LCD Data lines 0 - 15, scroll to the (Pin ID). Set **Function** to **EBID<Pin ID#>**

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/gfx_connection_lcd15.png)


## Generate Code

1. When done, before generating code, click Save MHC State as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/save_mhc_state.png)

2. Save the configuration in its default location when prompted.

3. Generate the code as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/generate_code_step1.png)

4. Click on the Generate button in the Generate Project window, keeping the default settings as shown below. If prompted for saving the configuration, click Save.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/generate_code_step2.png)

5. As the code is generated, MHC displays the progress as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/generate_code_step3.png)

6. Examine the generated code.

MHC will include all the MPLAB Harmony library files and generate the code based on the MHC selections. The generated code would add files and folders to your Harmony project

7. Navigate to the Projects tab to view the project tree structure.

8. Build the code by clicking on the **Clean and Build** icon ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/build.png) and verify that the project builds successfully.

## Add application UI code to project

The UI design is already developed. Use Graphics Composer to insert the design into your project.

Launch the **Graphics Composer** from the MHC/Tools Menu:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Launch%20MHGC.png)

* When MHGC’s Welcome Dialog is displayed. Click the **Create a new project using the new project wizard** button.

![Microchip Technology](images/quickstart_gc_newproject.png)

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) If the Welcome Dialog does not appear, it is because it had been disabled previously.  The Welcome Dialog can be re-enabled by using MHGC’s File > Settings > General menu:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Reenable%20Welcome%20Dialog.png)

* In the MPLAB Harmony Graphics Composer (MHGC) screen use the left-most icon to create a new graphics design.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Create%20New%20Design.png)

In the New Project Wizard, for the **Color Mode** step, 
* Select `RGB_565` 
* Click **NEXT**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_color_mode.png)

**Memory Size**

For the **Memory Size** step, accept the default Flash Memory Size and click **NEXT**. It is not recommended to change this setting for this tutorial.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_memory_size.png)

**Project Type**

For the **Project Type** step, chose the second option **create a new project using a basic template** and click **NEXT**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20New%20Project%20Wizard%20New%20Project%20Type.png)

The MHGC window will display the following image:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20MHGC%20Screen%20Design.png)

You are now ready to build the code!

## Build, program and observe outputs

1. Verify that the display is connected to GFX Connector on the Curiosity PIC32MZ EF 2.0 Development Board.

2. The Curiosity PIC32MZ EF 2.0 Development Board allows using the Embedded Debugger (EDBG ) for debugging. Connect the Type-A male to micro-B USB cable to micro-B DEBUG USB port to power and debug the Curiosity PIC32MZ EF 2.0 Development Board.

3. Go to **File > Project Properties** and make sure that the EDBG is selected as the debugger under the **Hardware Tools** and XC32 (v2.20) is selected as the **Compiler Toolchain** for XC32.

4. Clean and build your application by clicking on the **Clean and Build** button as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/clean_and_build_icon.png)

5. Program your application to the device, by clicking on the **Make and Program** button as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/make_and_program.png)

The deep-dive should build and program successfully. A compilation error could occur if a pin name is undefined. For example: 
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_undefined_pin.png) 

The demonstration will display the following UI:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Final%20Display.png)

# Observations

You observed that the application displayed the home screen. You were able to change screens and control widgets.

# Review

You have successfully created a deep-dive application using MPLAB Harmony v3 on Curiosity PIC32MZ EF 2.0. Your application used all the fundamental elements that go in building a graphics application. Your application successfully rendered a UI to the High-Performance 4.3" WQVGA Display Module. The application also took user from the display module.

In this application, you used MPLAB® Harmony Configurator (MHC) to configure Curiosity PIC32MZ EF 2.0. You used MHC to add and connect components. You used Pin Configurator to set up the pins for display and maXTouch controller.

# Summary

This guide provided you training of configuring and using all the fundamental components needed to build a graphics application on a Curiosity PIC32MZ EF 2.0 Development Board with MPLAB Harmony v3 Framework. As a next step, you may customize this application and reconfigure some of the components used in this tutorial. You could also add new components (PLIBs, etc.) to enhance this application to realize your end application.





## Run MPLABX

* **Launch the MPLAB X IDE**. 
    * From the File pull-down menu, select **New Project**. This will display the New Project dialog window. 
    * Proceed to **Creating New Project Tutorial Steps**

# Creating New Project Tutorial Steps

1. **Choose Project.**

* In Categories: window, Click **Microchip Embedded**
* In Projects window, Click **32-bit MPLAB Harmony Project**
* Click **Next**. 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_chooseproject.png)

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) If **32-bit MPLAB Harmony Project** is not visible repeat software installation steps **Install MHC** above.

2. **Framework Selection.** 
* Set **Framework Path:** to your Harmony v3 root installation directory. This path is not set by default. You must enter the path used at installation. 
* Select **Convert to Relative Path for Configuration**
* Click **Next**.

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) The Launch Framework Downloader button is used to download or configure a local framework. Because you have already installed H3, this button click is not required.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_manageframework.png)

3. **Project Settings.**  
* The **Location:** field is set by default, it is not recommended to change this setting for this tutorial.
* Set **Folder:** field to `pic32_mzef`. This will be the name of the MPLAB X project folder configured for PIC32 Curiosity 2.0 board. 
* Set **Name:** field to `my_quickstart`. This will be the name of your application displayed in MPLAB X. 
* Click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_mzcu_namelocation.png)

4. **Configuration Settings.** 
* Set **Name:** field to `pic32_mzef`. This will create a PIC32MZ folder for configuration settings.
* Select for **Device Family:** drop down, `PIC32MZ`. 
* Select for **Device Filter:** `2048`. This optional step helps narrow the possible device target selections to only this family.
* Select for **Target Device:** drop down, `PIC32MZ2048EFM144`. 
* Click **Finish**.

![Note](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) The selection of Target Device `PIC32MZ2048EFM144` is required. The device name will enable the listing of the supported BSP specific for this board later in this tutorial. Using a different device may not give any selections for the BSP.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_mzcu_configsettings.png)

* When **Finish** is clicked, the following message may be displayed while the configuration database setup dialog is loaded.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.PNG)

5. **Configuration Database Setup.** 
* Select the following packages to load into the project:  `gfx`, `core`, and `bsp`.
* Deselect all other packages.
* Click **Launch**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_confdbsetup.png)

* **Launching MPLAB Harmony Configurator**. The following message will be displayed while the project is loaded into MPLAB X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.PNG)

* **Initial Project Graph**. The following will be displayed after project is loaded into MPLAB X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_mzcu_pg1.png)

6. **Available Components BSP.**  
* Expand **Board Support Packages (BSPs)**. 
* Double-click **PIC32MZ Curiosity 2.0 BSP** component.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_mzcu_bsp.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_mzcu_pg2.png)

7. **Available Components Template.** 
* Expand **Graphics/Templates**. 
* Double-click the **Aria Graphics w/ PDA TM4301B Display** template component. 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_available_components2.PNG)

* Several dialogs will be displayed during the process. When prompted to:
   * "...activate these components?", select Yes. 
   * "...automatically make these connections?", select Yes. 
   * "...deactivate these components?", select Yes.

* **Project Graph**. The following will be displayed after all components are loaded into MPLAB X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_mzcu_pg3.PNG)

8. Launch the **Graphics Composer** from the MHC/Tools Menu:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Launch%20MHGC.png)

* When MHGC’s Welcome Dialog is displayed. Click the **Create a new project using the new project wizard** button.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_gc_newproject.png)

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) If the Welcome Dialog does not appear, it is because it had been disabled previously.  The Welcome Dialog can be re-enabled by using MHGC’s File > Settings > General menu:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Reenable%20Welcome%20Dialog.png)

* In the MPLAB Harmony Graphics Composer (MHGC) screen use the left-most icon to create a new graphics design.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Create%20New%20Design.png)

9. In the New Project Wizard, for the **Color Mode** step, 
* Select `RGB_565` 
* Click **NEXT**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_color_mode.PNG)

10. For the **Memory Size** step, accept the default Flash Memory Size and click **NEXT**. It is not recommended to change this setting for this tutorial.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_memory_size.PNG)

11. For the **Project Type** step, chose the second option **create a new project using a basic template** and click **NEXT**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20New%20Project%20Wizard%20New%20Project%20Type.png)

The MHGC window will display the following image:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20MHGC%20Screen%20Design.png)

12. Generate the application’s code for the first time. Select the **Generate Code** button of MHC’s window:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Generate%20Code.png)

Save the project’s configuration. Enter for **File name:** `pic32_mzef`.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzcu_savedb.png)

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

13. **Project Properties dialog.**  Right mouse click on the project’s name and bring up the Project Properties dialog

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Modify%20Project%20Properties.png)

* Under **Hardware Tool**, select `EDBG`. 
* Under **Compiler Toolchain**, select XC32 compiler `V2.20`. 
* Click OK.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Project%20Properties%20Mod2.png)

14. Select **Run Main Project**. This button will build, program, and run the application.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Run%20Main%20Project.png)

15. The following image should appear on the display:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Final%20Display.png)

Next Steps
* Learn how to add events to the project: [Adding Event to a Graphics Application ](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Adding-Event-to-a-Graphics-Application)
