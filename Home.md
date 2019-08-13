# **MPLAB® Harmony Graphics Suite**

## Summary
![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png) MPLAB® Harmony Graphics Suite is an extension of the MPLAB® ecosystem for creating embedded graphic firmware solutions on Microchip 32-bit microcontroller and microprocessor products. Find the [supported platforms](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/device_support) which include PIC32 and SAM family of devices.

## License

MPLAB® Harmony Graphics Suite is available for free. For information on what is included within a [release version](https://github.com/Microchip-MPLAB-Harmony/gfx/blob/master/readme.md), please read [release notes](https://github.com/Microchip-MPLAB-Harmony/gfx/blob/master/release_notes.md).

## Development Environment

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/graphics_suite.png)

MPLAB® Harmony Graphics Suite is not just a User Interface (UI) builder. It is a rich integrated development environment which shortens your time to market. It contains a graphics library written in C language, MPLAB Harmony drivers and hardware abstraction code, a Graphical User Interface (GUI) designer, and a application configurator. The suite produces efficient code that runs on Microchip PIC32 PIC and SAM devices.

### Features

<details><summary>Designer</summary>
<p>

MPLAB® Harmony Graphics Suite has its own integrated GUI design tool, [MPLAB®Harmony Graphics Composer (MHGC)](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki).  It is used to design and build graphical user interfaces (GUIs) from widgets contain in the graphics library. With its what-you-see-what-you-get (WYSWYG) editor a complete layout can be created and managed. 
MHGC contains a number of integrated tools which support the collaboration workflow between designers and developers to help create quick to market solutions. MHGC is tightly coupled with the graphics library to facilitate rapid prototyping and optimization of the application's graphical user interface (GUI). MPLAB® Harmony Graphics Suite's MHGC tool contains the following GUI designer features:

* Widget Layouts
* Asset and Image management
* Language Localization
* Strings and Fonts
* Event Management
* Palette Management 
* Heap Estimation

</p>
</details>

<details><summary>Graphics Library</summary>
<p>

Graphics rendering is made available through the [graphics library](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki). The graphics library is a  raster paint engine which support the drawing of the UI design on display modules using specific display controllers. The graphics library is specifically built to run in low-powered MCU environments. The library contains the following components:

* Images
The graphics library supports reading, decompression, and rendering of JPEG, PNG, and RAW, image formats.

* Internationalization
The graphics library supports Unicode for the encoding of displayable text strings. It supports the adaptation of text to different language using an internal translation method not requiring re-engineering.

* Layers
The graphics library supports multi-layer hardware platforms. The graphics library contain infrastructure that help separate UI components onto individual layers of a display controller.

* Acceleration
The graphics library supports a Graphics Processor Unit (GPU) platforms. The graphics library contain a hardware abstraction layer that helps to integrate hardware acceleration into applications.

</p>
</details>

<details><summary>Dynamic Drivers</summary>
<p>

MPLAB® Harmony Graphics Suite provides capability to create custom drivers for low-level hardware communication, API for display controller, GPU processor, touch screen controller, and camera controller communication through [graphics drivers](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki). The graphics drivers contains the following components:

* Display Controller Driver
MPLAB® Harmony Graphics Suite Drivers supports a wide range of displays, with a focus on LCDs. From QVGA to WVGA. It support multi-layer display controller, OLED, SPI, and parallel interfaces.

* GPU Driver 
MPLAB® Harmony Graphics Suite Drivers provides support for the PIC32MZ DA 2DGPU and the SAM GFX2D peripheral graphics accelerator.

* Touch Screen Driver
MPLAB® Harmony Graphics Suite Drivers provides support for single, two finger-touch, and gesture support for 2D maXTouch  Touch Screen controllers.

* Camera Driver

</p>
</details>

<details><summary>Configurator</summary>
<p>

MPLAB® Harmony Graphics Suite supports the configuration and generation of the code from the designer, graphics library, and drivers through [graphics configurator](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki). It produces custom code specific to the needs of a project. It provides a data setting environment to help bind modules, peripherals, widgets, memory, assets together into a final application for compilation.

MPLAB® Harmony Graphics Suite Configurator tool contains the following code configuration and generation components:

* libaria_harmony.h/c – These files provide the interface that binds libaria to the overall MPLAB Harmony framework. They contain the implementations for the standard state management, variable storage, and initialization and tasks functions. If the touch functionality is enabled then the touch bindings are also generated in libaria_harmony.c.

* libaria_init.h/c - These files contain the main initialization functions for the library state and screens. The header file contains all predefined information for the library state including screen IDs, schemes, and widget pointers. The main initialization function initializes all schemes and screens, creates all screen objects, and sets the initial state of the library context. As each screen must be capable of being created at any time, each screen has a unique create function that can be called at any time by the library. The libaria_init.c file contains these create functions.

* libaria_events.h/c – The event files contain the definitions and implementations of all enabled MHGC events. Each event implementation will contain all generated actions for that event.

* libaria_macros.h/c – The macro files contain the definitions and implementations of all defined MHGC screen macros. A macro is similar to an event in that it can contain actions. However, it is meant to be called from an external source such as the main application.

* libaria_config.h – This file contains configuration values for the library. These are controlled through settings defined in MHC.

* gfx_display_def.c – This file contains generated definitions for enabled graphics displays.
* gfx_driver_def.c – This file contains generated definitions for enabled graphics drivers.
* gfx_processor_def.c – This file contains generated definitions for enabled graphics processors.
* gfx_assets.h/c – These files contain generated asset data.

</p>
</details>

<details><summary>Example Applications</summary>
<p>

MPLAB Harmony Graphics Suite comes with a set of examples that exercises both MHGS software and Microchip development kit hardware. The apps are meant to be either a quickstart solution, demonstration of features, best practices, or signature UI illustration. These apps provide functionality that customers can use immediately in their solutions.

Apps included in a release have no special status other than to run on Microchip family of MCUs and MPUs. So a third-party app from other graphics toolkits may also be provided.

</p>
</details>


## Graphic Suite Tutorials

* [What is MPLAB Harmony graphics?](https://github.com/automaate/GFX_sandbox/wiki/MPLAB-Harmony-Graphics)
* [MPLAB Harmony Graphic Suite designer](https://github.com/automaate/GFX_sandbox/wiki/MPLAB-Harmony-Graphics)
* [MPLAB Harmony Graphic Suite graphics library](https://github.com/automaate/GFX_sandbox/wiki/MPLAB-Harmony-Graphics)
* [MPLAB Harmony Graphic Suite dynamic drivers](https://github.com/automaate/GFX_sandbox/wiki/MPLAB-Harmony-Graphics)
* [MPLAB Harmony Graphic Suite configurator](https://github.com/automaate/GFX_sandbox/wiki/MPLAB-Harmony-Graphics)

### Next Steps

If you are new to MPLAB® Harmony, you should probably start with these tutorials.

* [Getting Started with MPLAB® Harmony 3](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki) 
* [MPLAB® Harmony Configurator User Guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
* [Create your first peripheral library (PLIB) project](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/Create-your-first-peripheral-library-(PLIB)-project). 

If you are new to MPLAB® Harmony Graphics Suite, you should probably start with these tutorials.
* [Getting Started with MPLAB® Harmony Graphics Suite](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application)
* [Creating a New Graphics Application in MHC](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application)


If you are familiar with MPLAB® Harmony Graphics Suite
   *   [Creating Graphics Application without MHC](https://github.com/automaate/GFX_sandbox/wiki/Application-Deep-Dive)
   *   [Migrate an application from Harmony v2.06 to v3.04](https://github.com/automaate/GFX_sandbox/wiki/Application-Migration-v2.06----3.04)
   *   [Frequently Asked Questions (FAQs)](https://github.com/automaate/GFX_sandbox/wiki/Application-Troubleshooting)
