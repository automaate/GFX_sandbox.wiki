# ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png) **MPLAB® Harmony Graphics Suite**

[MPLAB® Harmony Graphics Suite](https://github.com/automaate/GFX_sandbox/wiki/MPLAB-Harmony-Graphics-Suite) is a free fast to market graphics software development environment for [MPLAB Harmony v3 Framework](https://www.microchip.com/mplab/mplab-harmony) on Microchip 32-bit family of devices.

## License

MPLAB Harmony Graphics Suite is available for free. Read the MPLAB Harmony v3 Integrated Software Framework non-exclusive [software agreement](https://github.com/Microchip-MPLAB-Harmony/gfx/blob/master/mplab_harmony_license.md).

## Download
[Download](https://microchipdeveloper.com/harmony3:mhc-overview#install) MPLAB Harmony v3 Framework. For information on what is included in a MPLAB Harmony Graphics Suite [release version](https://github.com/Microchip-MPLAB-Harmony/gfx/blob/master/readme.md), please read MPLAB Harmony Graphics Suite [release notes](https://github.com/Microchip-MPLAB-Harmony/gfx/blob/master/release_notes.md).

## Quickstart
Flash a pre-built [quickstart](https://microchip-mplab-harmony.github.io/gfx/00554.html) or a pre-built [signature](https://microchip-mplab-harmony.github.io/gfx_apps/00039.html) example. See a list of [supported development boards](https://github.com/automaate/GFX_sandbox/wiki/MPLAB%C2%AE-Harmony-Graphics-Suite-device-support).

## What is MPLAB Harmony Graphics Suite?

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/graphics_suite.png)

MPLAB Harmony Graphics Suite is not just a User Interface (UI) builder. It is a rich integrated development environment which shortens your time to market. It contains a graphics library written in C language, MPLAB Harmony drivers and hardware abstraction code, a Graphical User Interface (GUI) designer, and a application configurator. The suite produces efficient code that runs on Microchip PIC32 PIC and SAM devices.

### Key Features

<details><summary>Designer</summary>
<p>

MPLAB Harmony Graphics Suite has its own integrated GUI design tool, [MPLAB Harmony Graphics Composer (MHGC)](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki).  It is used to design and build graphical user interfaces (GUIs) from widgets contain in the graphics library. With its what-you-see-what-you-get (WYSWYG) editor, a complete layout can be created and managed. 
MHGC contains a number of integrated tools which support the collaboration workflow between designers and developers to help create quick to market solutions. MHGC is tightly coupled with the graphics library to facilitate rapid prototyping and optimization of the application's graphical user interface (GUI). MPLAB Harmony Graphics Suite's MHGC tool contains the following GUI designer features:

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

Graphics rendering is made available through the [graphics library](https://github.com/Microchip-MPLAB-Harmony/gfx/tree/master/doc). The graphics library is a 2-Dimensional (2D) raster paint engine which support the drawing of a complete UI design on display modules using specific display controllers. The graphics library is specifically built to run in low-powered low-resource environments. The library contains the following components:

* Images
The graphics library supports reading, decompression, and rendering of JPEG, PNG, and RAW, image formats.

* Internationalization
The graphics library supports Unicode for the encoding of displayable text strings. It supports the adaptation of text to different language using an internal translation method not requiring re-engineering.

* Layers
The graphics library supports multi-layer hardware platforms. The graphics library contain infrastructure that help separate UI components onto individual layers of a display controller.

* Acceleration
The graphics library supports a Graphics Processor Unit (GPU) platforms. The graphics library employs a hardware abstraction layer that helps to integrate hardware acceleration into applications.

</p>
</details>

<details><summary>Drivers</summary>
<p>

MPLAB Harmony Graphics Suite provides capability to create custom [graphics drivers](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki)for low-level hardware communication. The suite contains the following drivers:

* Display Controller Driver
MPLAB Harmony Graphics Suite Drivers supports a wide range of displays, with a focus on LCDs. From QVGA to WVGA. It supports multi-layer display controller, OLED, SPI, and parallel interfaces.

* GPU Driver 
MPLAB Harmony Graphics Suite Drivers provides support for the PIC32MZ DA 2DGPU and the SAM GFX2D peripheral graphics accelerator.

* Touch Screen Driver
MPLAB Harmony Graphics Suite Drivers provides support for single, two finger-touch, and gesture support for 2D maXTouch  Touch Screen controllers.

</p>
</details>

<details><summary>Configurator</summary>
<p>

MPLAB Harmony Graphics Suite supports the configuration and generation of the code from the designer, graphics library, and drivers through [graphics configurator](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Configurator). It produces custom code specific to the needs of a project. It provides a data setting environment to help bind modules, peripherals, widgets, memory, assets together into a final application for compilation.

</p>
</details>

<details><summary>Example Applications</summary>
<p>

MPLAB Harmony Graphics Suite comes with a set of examples that exercises both MHGS software and [Microchip Development Kits](https://www.microchip.com/design-centers/graphics/development-boards). The apps are meant to be either a quickstart solution, demonstration of features, best practices, or a signature UI illustration. These apps provide functionality that customers can use immediately in their solution.

Apps included in a release have no special status other than to run on Microchip family of MCUs and MPUs. So a third-party app from other graphics toolkits may also be provided in the suite.

</p>
</details>


## Graphic Suite Tutorials

* [Getting started with Graphics](https://github.com/automaate/GFX_sandbox/wiki/Application-Essentials)
* [Getting started with Configurator](https://github.com/automaate/GFX_sandbox/wiki/Configurator)
* [Getting started with Composer](https://github.com/automaate/GFX_sandbox/wiki/Composer)
* [Getting started with Graphics Library](https://github.com/automaate/GFX_sandbox/wiki/Graphics-Library)
* [Getting started with Display Manager](https://github.com/automaate/GFX_sandbox/wiki/Display-Manager)

### Next Steps

If you are new to MPLAB Harmony, you should probably start with these tutorials.

* [Getting Started with MPLAB Harmony 3](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki) 
* [MPLAB Harmony Configurator User Guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
* [Create your first peripheral library (PLIB) project](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/Create-your-first-peripheral-library-(PLIB)-project). 

If you are new to MPLAB Harmony Graphics Suite, you should probably start with these tutorials.
* [Getting Started with MPLAB Harmony Graphics Suite](https://github.com/automaate/GFX_sandbox/wiki/Application-Development-Process)
* [Creating a New Graphics Application in MHC](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application)


If you are familiar with MPLAB Harmony Graphics Suite
   *   [Creating Graphics Application on your board](https://github.com/automaate/GFX_sandbox/wiki/Application-Deep-Dive)
   *   [Migrate an application from Harmony v2.06 to v3.04](https://github.com/automaate/GFX_sandbox/wiki/Migrate-aria_quickstart--v2.06-to-3.04---pic32mz_ef_sk_meb2)
   *   [Frequently Asked Questions (FAQs)](https://github.com/automaate/GFX_sandbox/wiki/Application-Troubleshooting)


[Send Feedback](https://github.com/automaate/GFX_sandbox/issues)
