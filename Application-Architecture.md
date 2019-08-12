# Summary

This topic lists and describes the makeup of a MPLAB® Harmony Graphics Suite application. 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/architecture_harmony.png)

# Description

A collection of applications are provided with MPLAB® Harmony Graphics Suite to help new users get started with MPLAB® Harmony Graphics Suite development.

MPLAB® Harmony Graphics Suite includes a set of examples and demonstrations that cover nearly every aspect of Harmony graphics development. They are meant to be a scalable starting point, written to express one or more best MPLAB® Harmony Graphics Suite development practices.

You can run the applications on Microchip development kit hardware. Each application has a special set of documentation communicating its architecture, configuration needs, building requirements, and running instructions. In addition, each documentation contains illustrations to best help understanding.

The applications are listed below by development kit. Each example listed for a particular development kit is meant to illustrate how best to use MPLAB® Harmony Graphics Suite to do some particular task on that development kit, but for completeness the application will often use features from the suite that are generic across other development kits as well.

## Dev Kit Applications

| Dev Kit | Applications | Project Name|
| --- | --- | --- |
| [SAM C21N Xplained Pro Evaluation Kit](https://www.microchip.com/developmenttools/ProductDetails/PartNO/ATSAMC21-XPRO) | |
| | aria_quickstart | aria_qs_c21_xpld_xpro.X |
| [SAM E54 Xplained Pro Evaluation Kit](https://www.microchip.com/developmenttools/ProductDetails/PartNO/ATSAME54-XPRO) | |
| | legato_monitor | legato_mn_e54_cult_xpro_parallel.X |
| | legato_showcase | legato_sc_e54_cu_cpro_parallel.X |
| [SAM E70 Xplained Ultra Evaluation Kit](https://www.microchip.com/developmenttools/ProductDetails/PartNO/ATSAME70-XPLD) | |
| | aria_benchmark | aria_bm_e70_xu_tm4301b.X |
| | aria_showcase | aria_sc_e70_xu_tm4301b.X |
| | aria_showcase_reloaded | aria_scr_e70_xu_tm4301b_lut8.X |
| | aria_mxt_configure| aria_mc_e70_xu_tm4301b.X |
| [SAM A5D2 Xplained Ultra Evaluation Kit](https://www.microchip.com/developmenttools/ProductDetails/atsama5d2c-xult) | |
| | aria_benchmark | aria_bm_a5d2_xu_tm4301b.IAR |
| | aria_dashboard | aria_db_a5d2_xu_tm4301b.IAR |
|[Multimedia Expansion Board II](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320005-5) | |
| | aria_adventure  |aria_adv_mzda_intddr_sk_meb2_tm4301b.X|
| | aria_benchmark | aria_bm_mzda_intddr_sk_meb2_tm4301b.X|
| | aria_dashboard |aria_db_mzda_intddr_sk_meb2_tm4301b.X |
| <sub>* [5.0" WVGA PCAP Display Board](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/AC320005)</sub>| aria_dashboard |aria_db_mzda_intddr_sk_meb2_tm5000.X |
| | aria_image_viewer | aria_iv_mzda_sk_meb2_tm4301b.X|
| | aria_infotainment |aria_info_mzda_intddr_sk_meb2_tm4301b.X |
| | aria_oven_controller | aria_oc_mzdas_sk_meb2_tm4301b.X|
| | aria_radial_menu | aria_rm_mzda_intddr_sk_meb2_tm4301b.X|
| | aria_showcase | aria_qs_mzda_intddr_sk_meb2_tm4301b.X|
| [Curiosity PIC32MZ EF 2.0 Development Board](https://www.microchip.com/Developmenttools/ProductDetails/DM320209) | |
| <sub>* [5.0" WVGA PCAP Display Board](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/AC320005)<br>* [Curiosity PIC32MZ EF 2.0 Development Board](https://www.microchip.com/Developmenttools/ProductDetails/DM320209)</sub>| aria_thermostat | aria_th_mzef_cu_tm5000_ssd1963.X|

## Application Overview

MPLAB® Harmony Graphics Suite applications are made up of 3 parts.  An understanding of an applications will helpful for accomplishing your tasks throughout the whole application development life-cycle, from creating a project to deploying the application to the target platforms.

### Architecture of the Application
The architecture of an application is illustrated using a block diagram. The diagram help users understand how the application is organized and communicates the overall structure of the application and relationships between components. It is the first stage of the application design based on the hardware on which the application will run. In the application document the application architecture is illustrated using an image. The following image illustrates the data flow of an application using the graphics software library harmony library, hardware drivers, framebuffer, hardware peripherals, and external hardware.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/glcd_rgba8888_mxt_mzda_intddr_sk.PNG)

### Configuring the Application
The configuration of an application is illustrated using the Project Graph window. The Project Graph window contains the project graph diagram to show the Harmony components that are included in the application. Lines between components are drawn to satisfy components that depend on a capability that another component provides. Additional configuration can be performed here to satisfy application goals. Once configured, the application code for the configuration must be generated to produce the application and platform specific files necessary to run the solution. In the application document the application configuration is detailed. The following image illustrates the configuration of an application using the graphics software library harmony library, hardware drivers, framebuffer, hardware peripherals, and external hardware.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/glcd_rgba8888_mxt_mzda_intddr_sk_pj.PNG)

### Building the Application
The building of an application depends on the development kit. MPLAB X is the most common build tool. Harmony application will also use [IAR Embedded Workbench](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/AC320005)https://www.iar.com/iar-embedded-workbench/. In the application document the appropriate build requirements are detailed. The following table describes the build recipe for aria_showcase for PIC32MZ DA with Internal DDR Starter Kit, MEBII and PDA TM4301b Display:

| Dev Kit | Build Tool | Project Name | Configuration |
| --- | --- | --- | --- |
| [Multimedia Expansion Board II](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320005-5) | MPLAB X | aria_qs_mzda_intddr_sk_meb2_tm4301b.X | glcd_rgba8888_mxt_mzda_intddr_sk |


### Configure Hardware

The configuring of the hardware ensures that hardware is set to successful allow the application to run as expected. In the application document the appropriate hardware setup is illustrated using images. For example, the following image illustrates the configuration of an MEBII board to use external memory.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/APPS%20GFX%20aria%20J9%20pixel%20clock%20setup.png)

## Next Steps

If you are new to MPLAB® Harmony, you should probably start with a MPLAB® Harmony tutorial.

MPLAB® Harmony Tutorial
* [Getting Started with MPLAB® Harmony 3](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki) 
* [MPLAB® Harmony Configurator User Guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
* [Create your first peripheral library (PLIB) project](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/Create-your-first-peripheral-library-(PLIB)-project). 

If you are new to MPLAB® Harmony Graphics Suite, and want to start developing applications now, you can start by going through the [Creating a New Graphics Application](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application).





from the Examples and Demos Launcher application (except see QML Examples for special instructions for running those examples). In addition, Qt Creator can directly run these examples through the Welcome Page.

Contained here is the list of applications in MPLAB® Harmony Graphics Suite gfx and gfx_apps apps directories. These consists of small examples and larger demonstrations. They cover a range of topics, from basic use of widgets to step-by-step tutorials and end-to-end customer solutions.

Quickstart is a small example application provided to help new users get started with MPLAB® Harmony Graphics Suite.
Infotainment is a larger demonstration provided to help users create a production-like solutions.

If you are new to MPLAB® Harmony Graphics Suite, and want to start developing applications now, you can start by going through the Quickstart Tutorials.



 
