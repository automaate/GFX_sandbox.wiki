# Summary
A collection of application development tutorials are provided with MPLAB Harmony Graphics Suite to help users develop graphics applications.

# Description

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/iterative.png)

MPLAB Harmony Graphics Suite application development is an iterative process. A basic understanding of this process is helpful when referencing our released examples or building your own applications.

MPLAB Harmony Graphics Suite apps are developed using MPLAB Harmony Configurator. The configurator establishes a `harmony.prj` file for each application. The harmony.prj is used to store the PIC32 device name, dependent Harmony package information, as well as source to be used during compilation.

MPLAB Harmony Configurator tool is available in two forms: Stand-Alone mode or via MPLAB X. Both modes will support the selection of the 32-bit MCU or MPU. 

# Graphics Tutorials

* [Graphics Demonstration Explained](https://github.com/automaate/GFX_sandbox/wiki/Application-Components)
<!--- [UI Design with MHGC](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
 [Display Configuration with Display Manager](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
 [Code Generation with MHC](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
 [Run-time Exceptions with Legato Graphics Library](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
[Run-time Exceptions with Display Driver](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
[Evaluation and Peformance](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
-->

The rest of this document introduces the following iterative steps:

* New Project
* Configuration
* Composing
* Display Managing
* Generation

## New Project or Configuration

The process of establishing an MPLAB Harmony Graphics Suite application starts with the creation of a new Harmony 3 project using the MPLAB Harmony Project Wizard in MPLAB X or New Configuration in standalone version of MHC. Both methods provide an easy step by step method for establish your graphics application. Once the configuration is created, the remaining steps below are iterative. They are performed until the application its expected goals.


## Configuration

The first iterative step is configuration. A MPLAB Harmony application is made of functional software blocks. The MPLAB Harmony Configurator (MHC) tool provides a convenient GUI for selecting the software blocks. Each software block is inserted into the application project as C code written for specifically for the device selected for the project. It provides an easy drag-drop method for establish components for your graphics application. The application developer will select components and then configure them appropriately.

## Display Managing

After configuration, application development process continues with display driver creation. The MPLAB Harmony Configurator (MHC) contains a display driver creation and management tool to support the interface to a variety of industry displays. It provides everything needed to support the rendering of pixel on your display.

## Code Generation

Once configured and display is managed, the code can be generated. This step creates compile-able C-compliant code specific to your hardware and application specification. The step will display differences during generation if the recommended code is different than your current code. The code can be compiled in MPLAB X or third-party IDE.

## Next Steps

If you are new to MPLAB® Harmony, you should probably start with a MPLAB® Harmony tutorial.

MPLAB® Harmony Tutorial
* [Getting Started with MPLAB® Harmony 3](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki) 
* [MPLAB® Harmony Configurator User Guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
* [Create your first peripheral library (PLIB) project](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/Create-your-first-peripheral-library-(PLIB)-project). 

If you are new to MPLAB® Harmony Graphics Suite, and want to start developing applications now, you can start by going through the [Creating a New Graphics Application](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application)

