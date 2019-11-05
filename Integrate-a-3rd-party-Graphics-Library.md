
The MPLAB Harmony Graphics Suite contains a free graphics library to support the development of graphics applications on PIC32 and SAM devices. Alternatively, the suite provides support for users who prefer to use a third-party graphics library. 

## Supported third-party library vendors
* SEGGER [emWin](https://www.segger.com/products/user-interface/emwin/) is a professional embedded application library. emWin is designed to be independent of the target device. The suite provide integration facilities to connect emWin to the device, touch, and display. With emWin, direct (memory-mapped) and indirect display drivers are supported.


## Blank 
Blank is component within MHC. It is a gui-less library facility which provides a third-party library direct access to the frame buffer. Using Blank, a user is capable of integrating any C compile-able library with the MPLAB Harmony Graphics Suite and MPLAB Harmony peripheral libraries. Blank maintains a separation of tasks; focusing on control and data lines while the third-party library manages pixels mapped to video memory. With blank, only direct framebuffers are supported.