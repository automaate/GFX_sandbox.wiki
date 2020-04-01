# ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png) Quickstart generate an SSD1963 Display Controller Driver

This guide describes the basic steps necessary to produce a display driver for the SSD1963 display controller. The driver can be used with or without the Legato graphics library.

This guide uses the SAM E70 Xplained Ultra Evaluation Kit connected to a SSD1963 display controller. You will
build a simple application that displays an image and touch button. It starts with the creation
of a new MPLAB® project and finishes with a graphics application equivalent to legato_quickstart.

The demonstration will render the following image on the display:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/deep-dive_running.png)

<details><summary>Who should use this guide</summary>
<p>

This guide is intended for developers who want to generate a SSD1963 display driver. It creates the file **drv_gfx_exernal_controller.h** as well as the interface abstraction **gfx_driver** so that it can be used with any graphics library. 

This driver will be exercised on the [SAM E70 Xplained Ultra Evaluation Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113).

</p>
</details>

<details><summary>What this guide contains</summary>
<p>
You will build a simple application and generate a SSD1963 display driver that displays an image and touch button. It starts with the creation of a new MPLAB® project and finishes with a graphics application equivalent to legato_quickstart. Here are the primary steps to create a graphics application and SSD1963 display driver for your SAME70 hardware:

1. Create a new project and configure clock for SAME70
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
|[SAM E70 Xplained Ultra User's Guide](http://ww1.microchip.com/downloads/en/DeviceDoc/SAME70_Xplained_Ultra_Evaluation_User's%20Guide_DS70005389B.pdf) | User Guide with Schematics|
|[SSD1963 datasheet](http://www.solomon-systech.com/en/page/datasheet-request/)| Request a Solomon Systech SSD1963 datasheet|

## Hardware

|Hardware|Description|
|----|----|
|[SAM E70 Xplained Ultra Evaluation Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113)| Development Board |
|[WQVGA Display Module (AC320005-4)](https://www.microchip.com/Developmenttools/ProductDetails/AC320005-4). | High-Performance 4.3" WQVGA Display Module |
|[WQVGA Display Module from MEB II](https://www.microchip.com/Developmenttools/ProductDetails/DM320005-2) |  Alternative High-Performance 4.3" WQVGA Display Module if an MEB-II board is available |
|[SSD1963 LCD Controller Graphics Card](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/AC320214)| Graphics Controller|
| Standard USB A to micro-B cable| PC debugging connector. |

> **_NOTE:_** The SAM E70 Xplained Ultra Evaluation Kit includes an on-board Embedded Debugger (EDBG), which requires no additional hardware to get started. For programming/debugging, the EDBG connects to the host PC through the USB micro-B connector on the SAM E70 Xplained Ultra Evaluation Kit.

<details><summary>Hardware Setup</summary>
<p>

SAM E70 Xplained Ultra Evaluation Kit is connected to the display using the display ribbon cable. Programming is a board to PC link using a standard USB A to micro-B cable. The connection, illustrated below, provides power and debug communication.

![](https://github.com/automaate/GFX_sandbox/blob/master/imagessame70_ssd1963_hd.png)

![Important](images/Important%20Star.png) The board and display are powered by a Micro B – USB A cable from PC to the “USB Debug” port on the SAM E70 Xplained Ultra Evaluation Kit.
</p>
</details>

## Software

|Software|Description|Install|
|----|----|----|
| [MPLAB® X Integrated Development Environment ](https://www.microchip.com/mplab/mplab-x-ide)| v5.15 or later| [Install MPLAB IDE](https://microchipdeveloper.com/install:mplabx) |
| [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers) | v2.20 or later | [Install Compiler](https://microchipdeveloper.com/install:xc32)|
| [MPLAB® Harmony 3 ](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)| v3.5 or later | [Install Harmony v3](https://microchipdeveloper.com/harmony3:mhc-overview#install)|


> **_NOTE:_** This project has been verified to work with the following versions of software tools:
MPLAB X IDE v5.20, MPLAB XC32 Compiler v2.20, MPLAB Harmony v3.6.0

> **_NOTE:_** Because we regularly update our tools, occasionally you may discover an issue while using the newer versions. If you suspect that to be the case, we recommend that you use the same versions that the project was tested with.

</p>
</details>

# Getting Started

To get started with this tutorial, you should:
1. Install MHC
2. Configure hardware
3. Run MPLABX

## Install MHC
To install MHC, follow the [Harmony V3 MHC installation guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki). Upon completion, proceed to **Configure Hardware** steps below.

## Configure Hardware

SAM E70 Xplained Ultra board configuration is simply a board to PC connection using a standard USB A to micro-B cable. The connection provides power and debug communication. The connection is illustrated in the image below:

![](https://github.com/automaate/GFX_sandbox/blob/master/images/https://github.com/automaate/GFX_sandbox/blob/master/images.png)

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

1. **Choose Project**

* In Categories: window, Click **Microchip Embedded**
* In Projects window, Click **32-bit MPLAB Harmony Project**
* Click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_chooseproject.png)

![Important](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) If **32-bit MPLAB Harmony Project** is not visible repeat software installation steps **Install MHC** above.

2. **Framework Selection**
* Set **Framework Path:** to your Harmony v3 root installation directory. This path is not set by default. You must enter the path used at installation.
* Select **Convert to Relative Path for Configuration**
* Click **Next**.

![Important](images/Important%20Star.png) The Launch Framework Downloader button is used to download or configure a local framework. Because you have already installed H3, this button click is not required.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/quickstart_manageframework.png)

2. **Project Settings**
* The **Location:** field is set by default, it is not recommended to change this setting for this tutorial.
* Set **Folder:** field to `same70`. This will be the name of the MPLAB X project folder configured for SAM E70.
* Set **Name:** field to `my_project`. This will be the name of your application displayed in MPLAB X.
* Click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_name_location.png)

3. **Configuration Settings**
* Set **Name:** field to `same70`. This will create a same70 folder for configuration settings.
* Select for **Device Family:** drop down, `ATSAM`.
* Select for **Device Filter:** `same70`. This optional step helps narrow the possible device target selections to only this family.
* Select for **Target Device:** drop down, `ATSAME70Q21B`.
* Click **Finish**.

![Note](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) The selection of Target Device `ATSAME70Q21B` is required. The device name will enable the listing of the supported BSP specific for this board later in this tutorial. Using a different device may not give any selections for the BSP.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_config_seetings.png)

* When **Finish** is clicked, the following message may be displayed while the configuration database setup dialog is loaded.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.png)

4. **Configuration Database Setup**
* Click **Launch**

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_config_db_setup.png)

* **Launching MPLAB Harmony Configurator**. The following message will be displayed while the project is loaded into MPLAB X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.PNG)

The MHC plugin’s main window for the project will be displayed. This is the initial project graph.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_initial_project_view.png)

 The final project graph must look like the following.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_ssd1963_project_view.png)

> **_NOTE:_** The LE SSD1963 Display Driver component is not required. If it is displayed on the Project Graphic, you must remove it.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/same70_ssd1963_project_view_remove.png)


5. ## Create the SSD1963 Display Driver

To create a SSD1963 compliant driver set Configuration Options using the LE External Controller component. See image below. You will need to enter values for: 
* Base Driver
* Display Settings
* Initialization Settings
* Blit Buffer Function Settings

> **_NOTE:_** Use default values unless otherwise directed.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/le_external_controller_options_ssd1963_wvga.png)

### Base Driver

Use the following image to set your `Base Driver` options.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/le_eco_ssd1963_wvga_base.png)

### Display Settings

Use the following image to set your `Display Settings` options

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/le_eco_ssd1963_wvga_display.png)

### Reset Settings

Use the following image to set your `Reset Settings` options

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/le_eco_ssd1963_wvga_reset.png)

### Initialization Settings

Use the following image to set your `Initialization Settings` options

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/le_eco_ssd1963_wvga_init.png)

### Init Command Settings

Use the following images to set your `Init Command Settings` options

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/le_eco_ssd1963_wvga_cmd[0-4).png)
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/le_eco_ssd1963_wvga_cmd[5-6).png)
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/le_eco_ssd1963_wvga_cmd[7-9).png)
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/le_eco_ssd1963_wvga_cmd[10-11).png)

### Blit Buffer Function Settings

Use the following images to set your `Blit Buffer Function Settings` options

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/image/le_eco_ssd1963_wvga_blit.png)

##  Add application UI design to project

6. Launch **Legato Graphics Composer** from the MHC/Tools Menu:

![Microchip Technology](images/same54_launch_le_composer.png)

On the **Welcome Dialog**, select `Load`

![Microchip Technology](images/same54_load_existing_project.png)

Use an existing design at the following location:

*  <_harmony_root_>`\gfx\apps\legato_quickstart\firmware\src\config\ssd1963_rgb565_mxt_e70\ssd1963_rgb565_mxt_e70_design.zip`

![Microchip Technology](images/same54_load_project_file.png)

## Step 4. Generate Source Code
1. When done, before generating code, click the **Save** icon as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/save_mhc_step1.png)

2. Save the configuration in its default location when prompted.

3. Click on the **Code Generate** button as shown below to start generating code.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/generate_code_step1.png)

4. Click on the **Generate** button in the **Generate Project** window, keeping the default settings as shown below.
If prompted for saving the configuration, click **Save**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/generate_code_step2.png)

MHC will include all the MPLAB Harmony library files and generate the code based on the MHC selections. The generated code would add files and folders to your Harmony project.

## Step 5. Program Device

1. Clean and build your application by clicking on the **Clean and Build** button as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/clean_and_build_icon.png)

2. Program your application to the device, by clicking on the **Make and Program** button as shown below.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/make_and_program.png)