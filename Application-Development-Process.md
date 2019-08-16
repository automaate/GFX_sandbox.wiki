# Summary
A collection of application development tutorials are provided with MPLAB Harmony Graphics Suite to help users develop graphics applications using the MPLAB Harmony Graphics Suite development process.

# Description

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/iterative.png)

A collection of application development tutorials are provided with MPLAB Harmony Graphics Suite to help users develop graphics applications using the MPLAB Harmony Graphics Suite development process. The development process is an iterative activity as illustrated above. A basic understanding of this process is helpful when building your own applications or referencing our [GFX Apps](https://github.com/Microchip-MPLAB-Harmony/gfx_apps/tree/master/apps).

Note: Complete applications are part of each MPLAB Harmony distribution. Visit the [GFX](https://github.com/Microchip-MPLAB-Harmony/gfx/tree/master/apps) and [GFX Apps](https://github.com/Microchip-MPLAB-Harmony/gfx_apps/tree/master/apps) for more information. Each application contains a architecture diagram, project graphics, building instructions, and hardware configuration documentation. See: [Graphics Demonstration Explained](https://github.com/automaate/GFX_sandbox/wiki/Application-Components).

# MPLAB Harmony Graphics Suite Development Process

* New Project Creation
* Configuration
* Composing
* Display Managing
* Generation

## New Project or Configuration

The process of establishing an MPLAB Harmony Graphics Suite application starts with the creation of a new Harmony 3 project using the MPLAB Harmony Project Wizard in MPLAB X or New Configuration in standalone version of [MHC](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki). Both methods provide an easy step by step method for establish your graphics application for 32-bit MCU or MPU. 

MHC establishes a project file for each application, it is: `harmony.prj`. The harmony.prj is used to store the PIC32 device name, dependent Harmony package information, as well as C-compliant source code to be used during compilation.

Once the configuration is created, the remaining steps below are iterative. They are performed until the application meets its expected goals.

## Configuration

The first iterative step is configuration. A MPLAB Harmony application is made of functional software blocks. The MPLAB Harmony Configurator (MHC) tool provides a convenient GUI for selecting the software blocks. Each software block is inserted into the application project as C code written for specifically for the device selected for the project. It provides an easy drag-drop method for establish components for your graphics application. The application developer will select components and then configure them appropriately.

A component may be dependent on other components or none at all. Helpful red/green/yellow diamond icons will show the connection status. 
* red - connection is required
* green - connection is satisfied
* yellow - connection not required at this time

Note: There are two macro based components:  Board Support Support (BSP) and Graphics Templates. These BSPs are used to set specific configuration based on the device selected. Graphics Templates are used to set specific graphics connectivity such as display boards, external memory, touch input, and run-time RTOS support. These packages are not required, but are provided for ease-of-use. See: [deep-dive](https://github.com/automaate/GFX_sandbox/wiki/Application-Deep-Dive) to understand how to manually establish  connectivity using your hardware.

## Display Managing

A UI application cannot be visual until the display component has correct properties managed. After the configuration process, development continues with display driver property management. The MPLAB Harmony Configurator (MHC) contains a display driver creation and management tool to support the interface to a variety of industry displays. It provides everything needed to support the rendering of pixel on your display.

## Code Generation

Once configured and display is managed, the code can be generated. This step creates compile-able C-compliant code specific to your hardware and application specification. The step will display differences during generation if the recommended code is different than your current code. The code can be compiled in MPLAB X or third-party IDE.

# Graphics Tutorials

* [Graphics Demonstration Explained](https://github.com/automaate/GFX_sandbox/wiki/Application-Components)
<!--- [UI Design with MHGC](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
 [Display Configuration with Display Manager](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
 [Code Generation with MHC](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
 [Run-time Exceptions with Legato Graphics Library](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
[Run-time Exceptions with Display Driver](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
[Evaluation and Peformance](https://github.com/automaate/GFX_sandbox/wiki/Graphics-with-Legato-Graphics-Library)
-->

## Next Steps

If you are new to MPLAB® Harmony, you should probably start with a MPLAB® Harmony tutorial.

MPLAB® Harmony Tutorial
* [Getting Started with MPLAB® Harmony 3](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki) 
* [MPLAB® Harmony Configurator User Guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
* [Create your first peripheral library (PLIB) project](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/Create-your-first-peripheral-library-(PLIB)-project). 

If you are new to MPLAB® Harmony Graphics Suite, and want to start developing applications now, you can start by going through the [Creating a New Graphics Application](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application)

