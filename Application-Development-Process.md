# Summary
MPLAB Harmony Graphics Suite application development is an iterative process. A basic understanding of this process is helpful when referencing our released examples or building your own applications.

# Description

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/iterative.png)

MPLAB Harmony Graphics Suite apps are development using MPLAB X, MHC, MHGC and C language. The MPLAB X or third-party build tools such as IAR compile your written and generated code. For MPLAB X built applications a project.X file is used to store all build information. For all applications, a harmony.prj and configuration.xml are used to store the application Harmony components and UI design.

The rest of this document introduces the following tutorials:

# Graphics Tutorials

* [Graphics Demonstration Explained](https://github.com/automaate/GFX_sandbox/wiki/Application-Components)
* [UI Design with MHGC](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
* [Display Configuration with Display Manager](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
* [Code Generation with MHC](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
* [Run-time Exceptions with Legato Graphics Library](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
* [Run-time Exceptions with Display Driver](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
* [Evaluation and Peformance](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)

## Next Steps

If you are new to MPLAB® Harmony, you should probably start with a MPLAB® Harmony tutorial.

MPLAB® Harmony Tutorial
* [Getting Started with MPLAB® Harmony 3](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki) 
* [MPLAB® Harmony Configurator User Guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
* [Create your first peripheral library (PLIB) project](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/Create-your-first-peripheral-library-(PLIB)-project). 

If you are new to MPLAB® Harmony Graphics Suite, and want to start developing applications now, you can start by going through the [Creating a New Graphics Application](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application)






# Summary

This topic lists and describes the makeup of a MPLAB® Harmony Graphics Suite application. 

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/architecture_harmony.png)

# Description

A collection of applications are provided with MPLAB® Harmony Graphics Suite to help new users get started with MPLAB® Harmony Graphics Suite development.

MPLAB® Harmony Graphics Suite includes a set of examples and demonstrations that cover nearly every aspect of Harmony graphics development. They are meant to be a scalable starting point, written to express one or more best MPLAB® Harmony Graphics Suite development practices.

You can run the applications on Microchip development kit hardware. Each application has a special set of documentation communicating its architecture, configuration needs, building requirements, and running instructions. In addition, each documentation contains illustrations to best help understanding.

The applications target a specific development kit. Each example is meant to illustrate how best to use MPLAB® Harmony Graphics Suite to do some particular task on that development kit, but for completeness the application will often use features from the suite that are generic across other development kits as well.

## Applications Naming Example

| Dev Kit | Application Name | Project Name|
| --- | --- | --- |
| [SAM C21N Xplained Pro Evaluation Kit](https://www.microchip.com/developmenttools/ProductDetails/PartNO/ATSAMC21-XPRO) | |
| | aria_quickstart | aria_qs_c21_xpld_xpro.X |
| | legato_showcase | legato_sc_e54_cu_cpro_parallel.X |
| [SAM A5D2 Xplained Ultra Evaluation Kit](https://www.microchip.com/developmenttools/ProductDetails/atsama5d2c-xult) | |
| | aria_benchmark | aria_bm_a5d2_xu_tm4301b.IAR |
|[Multimedia Expansion Board II](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320005-5) | |
| | aria_adventure  |aria_adv_mzda_intddr_sk_meb2_tm4301b.X|
| <sub>* [5.0" WVGA PCAP Display Board](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/AC320005)</sub>| aria_dashboard |aria_db_mzda_intddr_sk_meb2_tm5000.X |

## Application Overview

Each MPLAB® Harmony Graphics Suite application are made up of 3 distinct phases listed below.  An understanding of the components of an application is helpful for accomplishing your future design tasks throughout the whole application development life-cycle, from creating a project to deploying the application to the target platforms.

1. Architecture
2. Configuration
3. Generating and Building
4. Hardware Setup

### Architecture of the Application
The architecture of an application is illustrated using a block diagram. The diagram help users understand how the application is organized and communicates its overall structure and relationships between its components. It is the first stage of the application design based on hardware on which the application will run. In the application document the application architecture is illustrated using an image. The following image illustrates the data flow of an application using the graphics software library harmony library, hardware drivers, framebuffer, hardware peripherals, and external hardware.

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

 