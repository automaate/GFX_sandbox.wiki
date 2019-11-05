
The MPLAB Harmony Graphics Suite contains a free graphics library for the development of graphics applications on PIC32 and SAM devices. Alternatively, the suite provides support for customers who prefer to use a third-party graphics library. 

## Supported third-party library vendors
* SEGGER [emWin](https://www.segger.com/products/user-interface/emwin/) is a professional embedded application library. emWin is designed to be independent of the target device. The suite provide integration facilities to connect emWin to the device, touch, and display. With emWin, direct (memory-mapped) and indirect display drivers are supported.


## Blank 
Blank is component within MHC. It is a gui-less library facility through which a third-party library can have direct access to the display frame buffer. Using Blank, a user is capable of integrating any C compile-able library with the MPLAB Harmony Graphics Suite and MPLAB Harmony peripheral libraries. Blank maintains a separation of tasks; focusing on display refresh through control and data lines while the third-party library manages pixels with direct access to mapped video memory. With blank, only direct framebuffers are supported, no facilities exists for external display controllers.

# Third-party QuickStart Tutorials

* [emWin QuickStart on Multimedia Expansion Board II](https://github.com/automaate/GFX_sandbox/wiki/emWin-QuickStart-on-Multimedia-Expansion-Board-II)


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