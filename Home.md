# **MPLAB® Harmony Graphics Suite**
This wiki provides a brief overview of MPLAB® Harmony Graphics Suite.
***
## Introduction
MPLAB® Harmony Graphics Suite is an extension of the MPLAB® ecosystem for creating embedded graphic firmware solutions. [Supported Platforms](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/device_support) include PIC32 and SAM Family devices.

## License

MPLAB® Harmony Graphics Suite is available for free. For information on what is included within the [Suite](https://github.com/Microchip-MPLAB-Harmony/gfx/blob/master/readme.md) and release versions please read [Release Notes](https://github.com/Microchip-MPLAB-Harmony/gfx/blob/master/release_notes.md).

## Features

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/graphics_suite.png)

MPLAB® Harmony Graphics Suite is not just a User Interface (UI) builder. It is a rich integrated development environment which shortens your time to market. It contains a Graphics Library written in C language, MPLAB Harmony Drivers and Hardware abstraction code, a Graphical User Interface (GUI) Designer, and a application Configurator. The suite produces code that can be compiled any standard compliant C compiler.

<details><summary><h3> Designer </h3></summary>
<p>

MPLAB® Harmony Graphics Suite has its own integrated GUI design tool, named MPLAB®Harmony Graphics Composer (MHGC).  It is used to design and build graphical user interfaces (GUIs) from widgets contain in the graphics library. With its what-you-see-what-you-get (WYSWYG) editor a complete layout can be created and managed. 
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

### Designer
MPLAB® Harmony Graphics Suite has its own integrated GUI design tool, named MPLAB®Harmony Graphics Composer (MHGC).  It is used to design and build graphical user interfaces (GUIs) from widgets contain in the graphics library. With its what-you-see-what-you-get (WYSWYG) editor a complete layout can be created and managed. 
MHGC contains a number of integrated tools which support the collaboration workflow between designers and developers to help create quick to market solutions. MHGC is tightly coupled with the graphics library to facilitate rapid prototyping and optimization of the application's graphical user interface (GUI). MPLAB® Harmony Graphics Suite's MHGC tool contains the following GUI designer features:
* Widget Layouts
* Asset and Image management
* Language Localization
* Strings and Fonts
* Event Management
* Palette Management 
* Heap Estimation

### Graphics Library
Graphics rendering is made available through the Aria or Legado middleware libraries. Both libraries are raster paint engines which support the drawing of the UI design on display modules using specific display controllers. Legado's value add over Aria, is performance. Both libraries contain the following components:

* Images
The graphics library supports reading, decompression, and rendering of JPEG, PNG, and RAW, image formats.

* Internationalization
The graphics library usages Unicode for the encoding of displayable text strings. It supports the adaptation of text to different language using an internal translation method not requiring re-engineering.

* Layers
The graphics library supports multi-layer hardware platforms. The graphics library contain infrastructure that help separate UI components onto individual layers of a display controller.

* Acceleration
The graphics library supports a Graphics Processor Unit (GPU) platforms. The graphics library contain a hardware abstraction layer that helps to integrate hardware acceleration into applications.

### Drivers
MPLAB® Harmony Graphics Suite provides interfaces for low-level hardware communication, API for display controller, GPU processor, touch screen controller, and camera controller communication. The Driver feature contains the following components:
* Display Controller Driver
MPLAB® Harmony Graphics Suite Drivers supports a wide range of displays, with a focus on LCDs. From QVGA to WVGA. It support multi-layer display controller, OLED, SPI, and parallel interfaces.

* GPU Driver 
MPLAB® Harmony Graphics Suite Drivers provides support for the PIC32MZ DA 2DGPU and the SAM GFX2D peripheral graphics accelerator.

* Touch Screen Driver
MPLAB® Harmony Graphics Suite Drivers provides support for single, two finger-touch, and gesture support for 2D maXTouch  Touch Screen controllers.

* Camera Driver

### Configurator
MPLAB® Harmony Graphics Suite configurator component supports the configuration and generation of the code from the designer, graphics library, and drivers. It produces custom code specific to the needs of a project. It provides a data setting environment to help bind modules, peripherals, widgets, memory, assets together into a final application for compilation.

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


### Here are some recommendations for what to do next

If you are new to MPLAB® Harmony, you should probably start with these tutorials.

* [Getting Started with MPLAB® Harmony 3](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki) 
* [MPLAB® Harmony Configurator User Guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
* [Create your first peripheral library (PLIB) project](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/Create-your-first-peripheral-library-(PLIB)-project). 

If you are new to MPLAB® Harmony Graphics Suite, you should probably start with these tutorials.
* [Getting Started with MPLAB® Harmony Graphics Suite](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application)
* [Creating a New Graphics Application](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application)


If you are familar with MPLAB® Harmony Graphics Suite
   *   Learn how to [Deep-Dive](https://github.com/automaate/GFX_sandbox/wiki/Application-Deep-Dive). A guide for creating a application from the ground up.
   *   Learn how to [Migrate](https://github.com/automaate/GFX_sandbox/wiki/Application-Migration-v2.06----3.04). A guide for migrating an application from Harmony v2.06 to v3.04. 
   *   Learn how to [Troubleshoot](https://github.com/automaate/GFX_sandbox/wiki/Application-Troubleshooting). A means for problem solving through a list of Frequently Asked Questions (FAQs) your issues.
