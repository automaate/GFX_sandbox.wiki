
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png) This guide describes the basic steps to create a graphics-enabled application using the [Multimedia Expansion Board II](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320005-5) with [PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/DM320010). You will build a simple application that displays an image and touch button. It starts with the creation of a new MPLAB® project and finishes with a graphics application equivalent to aria_quickstart.

The demonstration will render the following image on the display:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_running.png)

<details><summary>Who should use this guide</summary>
<p>

This guide is intended for developers who are building applications on a custom PIC32MZ DA setup similar to or the same as components on the [Multimedia Expansion Board II](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320005-5) and [PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/DM320010). 

</p>
</details>

<details><summary>What this guide contains</summary>
<p>
You will build a simple application that displays an image and touch button. It starts with the creation of a new MPLAB® project and finishes with a graphics application equivalent to aria_quickstart. Here are the primary steps to create a graphics application for your PIC32MZ DA hardware:

1. Create a new project and configure clock for PIC32MZ DA.
    *  Create MPLAB Harmony v3 Project using MPLAB X IDE
    *  Verify Clock Settings
2. Configure Harmony components for graphics middleware and drivers
3. Configure pins for external graphics communication
4. Generate Code
5. Add application code to project
6. Build, program and observe outputs
</p>
</details>

<details><summary>Materials you will need</summary>
<p>

## Documentation

|Documentation|Description|
|----|----|
|[Multimedia Expansion Board II (MEB II) User's Guide](http://ww1.microchip.com/downloads/en/DeviceDoc/70005148B.pdf) | Board User Guide with Schematics|
|[PIC32MZ DA Family Starter Kit User's Guide](http://ww1.microchip.com/downloads/en/DeviceDoc/70005311A.pdf) | MCU User Guide with Schematics|

## Hardware 

|Hardware|Description|
|----|----|
| [Multimedia Expansion Board II](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320005-5)|Development Board |
[PIC32MZ Embedded Graphics with Stacked DRAM (DA) Starter Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/DM320010)
| Standard USB A to mini-B cable| PC debugging connector. |

> **_NOTE:_** The PIC32 Starter Kit includes an on-board debugger, which requires no additional hardware to get started. For programming/debugging, the debug port connects to the host PC through the USB mini-B connector on the PIC32 Starter Kit.

<details><summary>Hardware Setup</summary>
<p>

On the MEB II, the EBIWE and LCD_PCLK (J9) must be jumpered to use the internal SRAM for graphics frame buffer. The J9 jumper is located on the bottom of the MEB II board, beneath where the starter kit is plugged into the board. Refer to the following figure for the exact location. 

![](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_j9right.png)

> **_NOTE:_** The board and display are powered by a Mini-B – USB A cable from PC to the “USB Debug” port on the MEB II board.
</p>
</details>

## Software

|Software|Description|Install|
|----|----|----|
| [MPLAB® X Integrated Development Environment ](https://www.microchip.com/mplab/mplab-x-ide)| v5.15 or later| [Install MPLAB IDE](https://microchipdeveloper.com/install:mplabx) |
| [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers) | v2.20 or later | [Install Compiler](https://microchipdeveloper.com/install:xc32)|
| [MPLAB® Harmony 3 ](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)| v3.5 or later | [Install Harmony v3](https://microchipdeveloper.com/harmony3:mhc-overview#install)|


> **_NOTE:_** This project has been verified to work with the following versions of software tools:
MPLAB X IDE v5.20, MPLAB XC32 Compiler v2.20, MPLAB Harmony v3.5.0

> **_NOTE:_** Because we regularly update our tools, occasionally you may discover an issue while using the newer versions. If you suspect that to be the case, we recommend that you use the same versions that the project was tested with.

</p>
</details>

# QuickStart steps

## Create a new MPLAB Harmony v3 project

1. Select **File > New Project** from the main IDE menu.

2. In the **Categories** pane, select **Microchip Embedded**. In the **Projects** pane, select **32-bit MPLAB Harmony 3 Project**, then click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/project_creation_setup.png)

> **_NOTE:_** If “32-Bit MPLAB Harmony 3 Project” is not displayed, [install MHC](https://microchipdeveloper.com/harmony3:mhc-overview#install).

3. In the **Framework Path** edit box, browse to the folder you downloaded the framework to. If you haven't done this, or want to download it to a different folder, click the **Launch Framework Downloader** button, then click **Next**.

> **_NOTE:_**  For more information on the framework downloader, see the, [Download MPLAB Harmony Framework](https://microchipdeveloper.com/harmony3:mhc-overview#download) section of the "MPLAB® Harmony Configurator Overview" page.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/project_path_setup.png)

4. In the **Project Settings** window, apply the following settings:

    * **Location**: Indicates the path to the root folder of the new project. All project files will be placed inside this folder. The project location can be any valid path, for example: **C:\microchip\harmony\v3**.
    * **Folder**: Indicates the name of the MPLABX .X folder. Enter “**pic32_mzda**” to create a **pic32_mzda.X** folder.

    * **Name**: Enter the project’s logical name as “**my_board**”. This is the name that will be shown from within the MPLAB X IDE.
    * Click **Next** to proceed to Configuration Settings.

> **_NOTE:_** **Folder** must be a valid directory name for your operating system. The **Path** box is read-only. It will update as you make changes to the other entries.


![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzda_newprj3.png)

5. Follow the steps below to set the project’s Configuration Settings.

    * **Name**: Enter the configuration name as “pic32_mzda”.
    * **Target Device**: Select “**PIC32MZ2064DAR169**” as the target device.
    * Click **Finish** to launch the MHC.

> **_NOTE:_** You can select the **Device Family** or enter a **Device Filter** to filter the list in **Target Device** in order to make it easier to locate the desired device.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzda_newprj4.png)

> **_NOTE:_** The **New Project Wizard** opens a Configuration Database Setup window to allow you to review the packages that will be used by the current project.

6. While the MHC tool launches, it will ask for the packages to be loaded. In the **Load** checkboxes list, select the **gfx**, **core**, and **bsp** packages and unselect all other packages.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzda_launch_step.png)

Click **Launch** to launch the MHC Configurator tool with the selected packages.

* **Launching MPLAB Harmony Configurator**. The following message will be displayed while the project is loaded into MPLAB X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.PNG)

7. The MHC plugin’s main window for the project will be displayed. This is the initial project graph.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_initial_project_graph.png)

8. Before proceeding, set up the compiler toolchain. Click on the **Projects** tab on the top left pane. Right click on the project name **my_board** and go to **Properties**.

Make sure that XC32 (v2.20) is selected as the Compiler Toolchain for XC32. Click on **Apply** and then click on **OK**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzda_xc32_setup.png)



### 1.2 Verify Clock Settings

1. Launch **Clock Diagram** by going to **MHC** tab in MPLABX IDE and then select **Tools > Clock Configuration**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzda_clock_configuration_open.png)

A new tab, Clock Diagram, is opened in the project’s main window.

2. Click on the Clock Diagram tab, scroll to the right and verify that **SYSCLK** is set to 200 MHz. Verify that REFCLK5 is ON and set to 200000000 Hz

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/clock_configuration_setup.png)

3. Verify that GLCD REFCLK5 is ON and set to 200000000 Hz. The REFCLK5 setting effects the Pixel Clock (Hz) via the Pixel Clock Divider. By default, the Pixel Clock Divider is set to 4 which produces a Pixel Clock of 50Hz when REFCLK5 is set to 200000000 Hz.

> **_NOTE:_** If your display requires a different pixel clock, you can change the divider using GLCD Configuration Options menu. This is illustrated below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzda_refclk.png)

## Configure Software

### Make Core Component Connections 

1. Because this is a Harmony based application, you will need to use the Harmony Core Service Component. 

Under the bottom left tab, **Available Components**, expand **Harmony**.
Double click or drag and drop **Core** to add the Harmony Core Service to the project graph. When prompted to activate FreeRTOS, click **No**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_coreselect.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_nortos.png)

2. You will also need the **Time System Service**.  

> **_NOTE:_** Harmony components lists Current Consumers and Available Consumers when a right click occurs on the circle icons. 

* On the **Harmony Core Service** component, right click the **Core Service** icon, select **Available Consumers**, then select **TIME(sys_time)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_timeselect.png)

* On the **Time System Service** component, right click the **TMR** diamond icon, select **CORE_TIMER(core_timer)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_coretimer.png)

Because this is a GFX enabled application, you will need to select a graphics library. For this tutorial, we will use **Aria**. 

3. Under the bottom left tab, **Available Components**, expand **Graphics>Middleware**. Double click or drag and drop **Aria** to add the Aria graphics library to the project graph.

4. On the **Aria** component, right click the **GFX HAL** diamond icon, select **Satisfiers**, and select **GFX Core**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_halselect.png)

5. On the **GFX Core** component, right click the **Display Driver** diamond icon icon, select **Satisfiers**, and select **GLCD**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzda_glcdselect.png)

6. On the **GFX Core** component, right click **Graphics Display** diamond icon, select **Satisfiers**, and select **PDA TM4301B (gfx_disp_pdatm4301b_480x272)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_4301select.png)

7. On the PDA TM4301B component, right click **Touch Panel** diamond icon, select **Consumers**, and select **MaXTouch Controller (gfx_maxtouch_controller)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_mxtselect.png)

9. On the MaXTouch Controller component, right click **DRV_I2C** diamond icon, select **Satisfiers**, and select **I2C (drv_i2c)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_i2cselect.png)

10. On the **MaXTouch Controller** component, right click **Input System Service** circle icon, select **Available Satisfiers**, and select **Input System Service (sys_input)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_sysinselect.png)

11. On the **I2C Driver** component, right click Input **I2C** diamond icon, select **Satisfiers**, and select **I2C1 (i2c1)**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_i2c1select.png)

On completion, your **Project Graph** window should look similar to the following image:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzda_project_graph.png)

If the display needs to be configured, then you will need to launch **Display Manager**.  For this tutorial, Display Managing is not required. See Getting started with Display Manager for more information.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_launch_displaymanager.png)

## Configure Hardware

Using the Multimedia Expansion Board II schematics obtained from the [Multimedia Expansion Board II (MEB II) User's Guide](http://ww1.microchip.com/downloads/en/DeviceDoc/70005148B.pdf) and [PIC32MZ DA Family Starter Kit User's Guide](http://ww1.microchip.com/downloads/en/DeviceDoc/70005311A.pdf), the following PINs are required for successful graphics communication. Note: the drv_maxtouch driver require specific names for its pins. If you do not have the correct pin names a compiler output will display an error along with the expected name.

> **_NOTE:_** If you are using a schematic for your custom board, map the required graphics pins to your board.

For appropriate pin requirements, 

see **1.11 Graphics Connector/GFX Card Interface** Table 1-9. Graphics Pinout.
The following table communicate the Pin Description to Port Mapping needed assign the appropriate names in the Pin Settings configuration table. It is helpful that customers create create a similar table of ports for their boards.

#### MEB-II J1 Connector - FIGURE A-6:STARTER KIT CONNECTOR 

| Pin Number | Function|
| --- | --- | 
| 93 | INT1/Touch_INT |
| 124| SCL1/TOUCH_SCL |
| 126| SDA1/TOUCH_SDA |
| 3 | LCD_BLEN |

#### Starter Kit Connector  - FIGURE A-10:PIC32MZ DA SK BASE BOARD SCHEMATICS (3 OF 5)
| Pin Number | Pin ID|
| --- | --- | 
| 93 | RB1 |
| 124| RA14 |
| 126| RA15 |
| 3 | RE3|

#### MCU Connection - TABLE 4:    PIN NAMES FOR 169-PIN DEVICE
| Ball/Pin Number | Pin ID| Name| Function|Direction|Latch|
| --- | --- | --- | --- | --- | --- | 
| B9| RB1 | BSP_MAXTOUCH_CHG | GPIO | In| |
| M11| RA14 | SCL1 | SCL1 ||
| N11| RA15 | SDA1 | SDA1 ||
| M3 | RE3| TM4301B_BACKLIGHT| GPIO| OUT| High|

1. Open the Pin Configuration tabs by clicking **MHC > Tools > Pin Configuration**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/open_pin_configuration.png)

2. Select the MHC Pin Settings tab and sort the entries by Port names as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzda_ports_pins_setup.png)

* Scroll down to the RA14(Pin #M11) as shown below. Set **Function** to **SCL1**, set **Name** field to **SCL1**.

* Scroll down to the RA15(Pin #N11) as shown below. Set **Function** to **SDA1**, set **Name** field to **SDA1**. 

* Scroll down to the RB1 (Pin #B9) as shown below. Set **Function** to **GPIO**, set **Name** field to **BSP_MAXTOUCH_CHG**. Set **DIRECTION** to **In**.

* Scroll down to the RE3(Pin #M3) as shown below. Set **Function** to **GPIO**, set **Name** field to **TM4301B_BACKLIGHT**. Set **DIRECTION** to **OUT**. Set **LATCH** to **HIGH**.

3. If you are using the MEB-II board, verify that your pins are as illustrated below. If you are using a custom board and schematic, your pins settings may have a different Pin Number and Pin ID.


![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_pinsettings1.png)
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/pic32_mzef_mebii_pinsettings2.png)

## 4. Generate Code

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

## 5. Add application UI code to project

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

## 6. Build, program and observe outputs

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

## Observations

You observed that the application displayed the home screen. You were able to change screens and control widgets.

## Review

You have successfully created a deep-dive application using MPLAB Harmony v3 on Curiosity PIC32MZ EF 2.0. Your application used all the fundamental elements that go in building a graphics application. Your application successfully rendered a UI to the High-Performance 4.3" WQVGA Display Module. The application also took user from the display module.

In this application, you used MPLAB® Harmony Configurator (MHC) to configure Curiosity PIC32MZ EF 2.0. You used MHC to add and connect components. You used Pin Configurator to set up the pins for display and maxTouch controller.

## Summary

This guide provided you training of configuring and using all the fundamental components needed to build a graphics application on a Curiosity PIC32MZ EF 2.0 Development Board with MPLAB Harmony v3 Framework. As a next step, you may customize this application and reconfigure some of the components used in this tutorial. You could also add new components (PLIBs, etc.) to enhance this application to realize your end application.



