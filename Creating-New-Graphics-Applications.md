
## Summary

This topic describes the basic steps to create a graphics-enabled application from scratch, starting with a blank MPLAB project and finishing with a graphics application equivalent to aria_quickstart.

## Description

This tutorial provides information on how to create a new touch input-enabled graphics project using the MPLAB Harmony Graphics Composer (MHGC). The following hardware setups are supported:
* SAM E70 Xplained Ultra board (DM320113) with High-Performance 4.3" WQVGA Display Module with maXTouch
(AC320005-4) Display (Plus ICD4 In-Circuit Debugger (dv164045), ICD4/PICKit Adapter Board (ac102015))

## Getting Started

To get started with this tutorial, you should:

1. Obtain SAM E70 Xplained Ultra board (DM320113) with High-Performance 4.3" WQVGA Display Module with maXTouch (AC320005-4) Display (Plus ICD4 In-Circuit Debugger (dv164045), ICD4/PICKit Adapter Board (ac102015))
2. Install the XC32® Compiler Suite.
3. Install the MPLAB® X IDE
4. Install the MPLAB Harmony 3 Configurator (MHC) plug-in.
5. Download the minimum required packages. The MHC provides a convenient downloader, shown in the following image, for cloning MPLAB Harmony 3 packages.
6. Use the MHC to create, configure, and generate a new project for your selected processor.

## Configuring the SAM E70 Xplained Ultra board

Configuring the SAM E70 will depend on which programming option chosen. There are two programming options:
1.  Programming using the Micro B Embedded Debugger (EDBG) port. Power to the board can also be supplied via this connection. 
2. Programming using the ICD4 debugger with the ICD4/PICKit 4 Target Adapter Board (Power has to be provided from power supply in this alternative setup). 

The image below shows both the EDBG and the ICD4 connection options:

![](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Final%20Setup.png)
 
Configuring the 4.3” WQVGA Display requires disconnecting the ribbon cable that connects the display to the interposer board.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Bottom%of%20WQVGA%20Display.png)

First, release the ribbon cable from the interposer board. Next, release the black clamp on the E70’s J2 connector and turn the display over. Finally, insert the ribbon cable into J2 and close the clamp.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Connecting%20Ribbon%20Cable.png)

The board and display are powered by a Micro B – USB A cable from PC to the “Debug USB” port on the E70 board. The ICD4 Debugger and ICD4/PICKit4 Adapter Board are connected as shown above.

## Tutorial Steps

* **Launch the MPLAB X IDE**. From the File pull-down menu, select **New Project**. (This will display the New Project dialog window.)

1. **Choose Project.**  On the New Project dialog window, set **Projects** window to **32-bit MPLAB Harmony Project**, then click **Next**. This will run the **MPLAB® Harmony New Project Wizard**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_new_project_dialog.PNG)

2. **Framework Selection.** Set **Framework Path:** to a well-known directory on your disk. Select **Convert to Relative Path for Configuration**, then click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_new_project_dialog2.PNG)

3. **Project Settings.**  Use default **Location:** path provided. There is no need to change as it can be any valid path on your disk. Set **Folder:** path to sam_e70. This will be the name of the MPLAB X project folder configured for SAM E70. Set **Name:** path to **new_app**. This name will be the name of your application. Then click **Next**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_new_project_dialog3.PNG)

4. **Configuration Settings.** Set **Name:** to sam_e70. This create a sam_e70 folder for configuration settings. Select for **Device Filter:** same70. Select for **Device Family:**: ATSAME70Q20B. Then click **Finish**.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_new_project_dialog4.PNG)

* **Launching MPLAB Harmony Configurator**. The following message will be displayed while the configuration database setup dialog is provided.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.PNG)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_config_db_setup.PNG)

5. **Configuration Database Setup.** Deselect the following **Load** packages: audio, bt, crypto, net, and usb. Use the default Device Family (DFP) and CMSIS paths. Then click **Launch**.

* **Launching MPLAB Harmony Configurator**. The following message will be displayed while the project is loaded into MPLAP X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_launching_configurator.PNG)

* **Initial Project Graph**. The following will be displayed after project is loaded into MPLAP X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_project_graph1.PNG)

6. **Available Components BSP.**  Expand **Board Support Packages (BSPs)**. Double-click the **SAM E70 Xplained Ultra BSP** component.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_available_components1.PNG)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_project_graph2.PNG)

7. **Available Components Template.** Expand  **Graphics/Templates**. Double-click the **Aria Graphics w/ PDA TM4301B Display** template component. 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_available_components2.PNG)

* **Confirm Component Auto-Activation**. Several dialogs will be displayed during the process. When prompted to "...activate these components?", select Yes. When asked to "...automatically make these connections?", select Yes. When asked to "...deactivate these components?", select Yes.

* **Project Graph**. The following will be displayed after all components are loaded into MPLAP X.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/cnga_project_graph3.PNG)

8. Launch the **Graphics Composer** from the MHC/Tools Menu:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Launch%20MHGC.png)

Next, the MHGC’s Welcome Dialog should appear. Click the first icon to create a new graphics design.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20MHGC%20Welcome%20Dialog.png)

If the Welcome Dialog does not appear, it is because it had been disabled previously. In the MPLAB Harmony Graphics Composer (MHGC) screen use the left-most icon to create a new graphics design.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Create%20New%20Design.png)

NOTE: The Welcome Dialog can be re-enabled by using MHGC’s File > Settings > General menu:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Reenable%20Welcome%20Dialog.png)

9. In the New Project Wizard, for the Color Mode step, select RGB_565 and hit **NEXT**.
10. For the Memory Size step, accept the default Flash Memory Size and hit **NEXT**.
11. For the Project Type step, chose the second option to create a new project using a basic template:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20New%20Project%20Wizard%20New%20Project%20Type.png)

The MHGC window should now show:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20MHGC%20Screen%20Design.png)

12. Launch the Pin Configuration tool and verify that the display is correctly setup:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Launch%20Pin%20Config%20Tool.png)

13. Generate the application’s code for the first time. Select the Generate Code button of MHC’s window:

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Generat%20Code.png)

Save the project’s configuration (any name will do for the .xml file):

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Modified%20Config%20Save%20As.png)

Select USER_ALL as the Merge Strategy : 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Generate%20Project%20USER_ALL.png)

Click Generate: 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/QSG%2060%20Seconds%20Click%20Generate.png)

Now the project’s initial software has been configured.

**NOTE**: Here is a brief explanation of the different merge strategies that are available:
* **ALL**: The user will be prompted with a merge window for all generated files. This includes files that have no user modifications but are changed because of changes in MHC configuration or component updates. (This choice is always the safest.)
* **USER_ALL**: The user will always be prompted with a merge window for all generated files that contain user modifications.
* **USER_RECENT**: The user will be prompted with a merge window for all generated files that contain user modifications.
* **OVERWRITE**: All generated file content will be replaced by the contents of this generate operation. All user changes will be overwritten.

14. Right mouse click on the project’s name and bring up the Project Properties dialog


Right mouse click on the project’s name and bring up the Project Properties dialog:

![Microchip Technology](images/QSG%2060%20Seconds%20Modify%20Project%20Properties.png)

Select the debugger (here ICD 4) and the XC32 compiler (here V2.15). Then hit OK.

# Insert image here QSG 60 project properties mod
![Microchip Technology](images/QSG%2060%20Seconds%20Project%20Properties%20Mod.png)

If you are using the Embedded Debugger (EDBG) instead: 



![Microchip Technology](images/QSG%2060%20Seconds%20Project%20Properties%20Mod2.png)

15. Build and run the project:

![Microchip Technology](images/QSG%2060%20Seconds%20Run%20Main%20Project.png)

16. The follow should appear on the display:

![Microchip Technology](images/QSG%2060%20Seconds%20Final%20Display.png)






.


Graph



![Microchip Technology](images/QSG%2060%20Seconds%20New%20Project%20Name%20and%20Loc.png)

Select Finish when done.

4. In the MPLAB Harmony Launcher dialog window select the Launch Path that corresponds to the Harmony installation to be used. In the example below, both MPLAB X IDE’s default configuration and the project’s path point to the same MPLAB Harmony installation:

![Microchip Technology](images/QSG%2060%20Seconds%20Harmony%20Launcher%20Example.png)

The select the **Launch** button. When the “Configuration Database Setup” dialog window appears, just select **Launch**:

![Microchip Technology](images/QSG%2060%20Seconds%20Config%20Database%20Setup.png)

MHC’s component graph should show:

![Microchip Technology](images/QSG%2060%20Seconds%20Final%20Project%20Graph.png)

5. In the MHC’s Available Components panel drag and drop the SAM E70 Xplained Ultra BSP onto the project’s Component
Graph

![Microchip Technology](images/QSG%2060%20Seconds%20Chose%20BSP.png)

6. Next drag the Aria Graphics w/ PDA TM4301B Display graphics template onto the project graph:

![Microchip Technology](images/QSG%2060%20Seconds%20Choose%20Graphics%20Template.png)

Then answer **Yes** to all the dialogs that follow. The Project Graph should show:

![Microchip Technology](images/QSG%2060%20Seconds%20Initial%20Project%20Graph.png)

After rearranging the components:

![Microchip Technology](images/QSG%2060%20Seconds%20Final%20Project%20Graph.png)

7. Launch the Graphics Composer from the MHC Tools Menu:

![Microchip Technology](images/QSG%2060%20Seconds%20Launch%20MHGC.png)

Next, the MHGC’s Welcome Dialog should appear. Click the first icon to create a new graphics design.

![Microchip Technology](images/QSG%2060%20Seconds%20MHGC%20Welcome%20Dialog.png)

If the Welcome Dialog does not appear, it is because it had been disabled previously. In the MPLAB Harmony Graphics Composer (MHGC) screen use the left-most icon to create a new graphics design.

![Microchip Technology](images/QSG%2060%20Seconds%20Create%20New%20Design.png)

NOTE: The Welcome Dialog can be re-enabled by using MHGC’s File > Settings > General menu:

![Microchip Technology](images/QSG%2060%20Seconds%20Reenable%20Welcome%20Dialog.png)

8. In the New Project Wizard, for the Color Mode step, select RGB_565 and hit **NEXT**.
9. For the Memory Size step, accept the default Flash Memory Size and hit **NEXT**.
10. For the Project Type step, chose the second option to create a new project using a basic template:

![Microchip Technology](images/QSG%2060%20Seconds%20New%20Project%20Wizard%20New%20Project%20Type.png)

The MHGC window should now show:

![Microchip Technology](images/QSG%2060%20Seconds%20MHGC%20Screen%20Design.png)

11. Launch the Pin Configuration tool and verify that the display is correctly setup:

![Microchip Technology](images/QSG%2060%20Seconds%20Launch%20Pin%20Config%20Tool.png)

12. Generate the application’s code for the first time. Select the Generate Code button of MHC’s window:

![Microchip Technology](images/QSG%2060%20Seconds%20Generat%20Code.png)

Save the project’s configuration (any name will do for the .xml file):

![Microchip Technology](images/QSG%2060%20Seconds%20Modified%20Config%20Save%20As.png)

Select USER_ALL as the Merge Strategy : 

![Microchip Technology](images/QSG%2060%20Seconds%20Generate%20Project%20USER_ALL.png)

Click Generate: 

![Microchip Technology](images/QSG%2060%20Seconds%20Click%20Generate.png)

Now the project’s initial software has been configured.

**NOTE**: Here is a brief explanation of the different merge strategies that are available:
* **ALL**: The user will be prompted with a merge window for all generated files. This includes files that have no user modifications but are changed because of changes in MHC configuration or component updates. (This choice is always the safest.)
* **USER_ALL**: The user will always be prompted with a merge window for all generated files that contain user modifications.
* **USER_RECENT**: The user will be prompted with a merge window for all generated files that contain user modifications.
* **OVERWRITE**: All generated file content will be replaced by the contents of this generate operation. All user changes will be overwritten.

13. Right mouse click on the project’s name and bring up the Project Properties dialog


Right mouse click on the project’s name and bring up the Project Properties dialog:

![Microchip Technology](images/QSG%2060%20Seconds%20Modify%20Project%20Properties.png)

Select the debugger (here ICD 4) and the XC32 compiler (here V2.15). Then hit OK.

# Insert image here QSG 60 project properties mod
![Microchip Technology](images/QSG%2060%20Seconds%20Project%20Properties%20Mod.png)

If you are using the Embedded Debugger (EDBG) instead: 



![Microchip Technology](images/QSG%2060%20Seconds%20Project%20Properties%20Mod2.png)

14. Build and run the project:

![Microchip Technology](images/QSG%2060%20Seconds%20Run%20Main%20Project.png)

15. The follow should appear on the display:

![Microchip Technology](images/QSG%2060%20Seconds%20Final%20Display.png)

Next Steps
* Learn how to add events to the project: [Adding Event to a Graphics Application ](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Adding-Event-to-a-Graphics-Application)
