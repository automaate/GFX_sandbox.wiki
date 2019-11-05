
The MPLAB Harmony Graphics Suite contains a free graphics library for the development of graphics applications on PIC32 and SAM devices. Alternatively, the suite provides support for customers who prefer to use a third-party graphics library. 

## Supported third-party library vendors
* SEGGER [emWin](https://www.segger.com/products/user-interface/emwin/) is a professional embedded application library. emWin is designed to be independent of the target device. The suite provide integration facilities to connect emWin to the device, touch, and display. With emWin, direct (memory-mapped) and indirect display drivers are supported.


## Blank 
Blank is component within MHC. It is a gui-less library facility through which a third-party library can have direct access to the display frame buffer. Using Blank, a user is capable of integrating any C compile-able library with the MPLAB Harmony Graphics Suite and MPLAB Harmony peripheral libraries. Blank maintains a separation of tasks; focusing on display refresh through control and data lines while the third-party library manages pixels with direct access to mapped video memory. With blank, only direct framebuffers are supported, no facilities exists for external display controllers.