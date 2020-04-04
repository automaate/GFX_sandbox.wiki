# ![Microchip Technology](images/mhgs.png) Display Driver Support

MPLAB Harmony Graphics Suite contains the following display driver support:
* Microchip MZ DA [GLCD](https://www.microchip.com/design-centers/32-bit/pic-32-bit-mcus/pic32mz-da-family)
* Microchip MCU direct-drive LCC
* External Controllers (eg. SSD1963, ili9488)

## Microchip MZ DA GLCD driver
The Suite contains integrated support for Microchip’s MZ DA GLCD Controller. Through the GLCD Controller 
component, a driver is configured and generated for various display sizes. No coding is required.


## Microchip MCU direct-drive LCC

## External Controllers

The Suite also contains support for specific classes of third-party external display controllers.
The code for these controllers are generated from configuration input through MHC's External Controller
component. 

### Supporting Third-Party Display Modules

Third-Party Display Modules
* Different resolutions 
* Different Interfaces
* Different Display Controller vendors

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/display_driver_display_module.png)


### The External Controller Driver Generator

Generate a custom driver for a class of Display Controller Chips. Examples are ILI9488, SSD1963, ST7796S and SSD1351
* That uses a SPI 4-line or Parallel (16- or 8-bit) 8080 interface
* That uses [command] + [data] writes for setup and frame data
* That writes frame data using Column/Row addressing
* Supports 16-bit RGB565 color mode

For other Display Controllers, it can generate a skeleton driver that ties to the graphics library.


![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/display_driver_generator.png)


## Using the External Controller Driver Generator

Add the driver component to the project like a regular external controller driver
* Graphics > Driver > External Controller (Aria)
* Graphics > Driver > LE External Controller (Legato)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/display_driver_component.png)

Like a regular external controller driver
* Connect External Controller Driver component to library 
* Connect the appropriate Display Interface component (SPI or Parallel)


![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/display_driver_interface.png)


# Configuring the External Controller Driver Generator

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/display_driver_display_config.png)

# Generated Custom Driver

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/display_driver_config.png)

# Generating a Stub Display Controller Driver

If the target external display controller has an unsupported pixel transfer protocol, set Generate Mode to ‘Stub’

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/display_driver_pixel1.png)

This will generate stub pixel transfer functions definitions that must be completed manually.


![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/display_driver_pixel2.png)

![Note](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png)  #error is added for enforcement. Remove or disable #error when definition is completed.


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)