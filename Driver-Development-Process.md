# ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png) Driver Development Process

A collection of driver development tutorials are provided with MPLAB Harmony Graphics
Suite to help users develop graphics drivers using the MPLAB Harmony Graphics Suite
development process.

The MPLAB Harmony Graphics Suite offers display driver and touch driver development
support. 

## Display Driver Components

* LE GLCD Controller Component
* LE ILI9488 Controller Component
* LE LCC Controller Component
* LE SSD1936 Controller Component
* LE External Controller Component

The LE drivers for GLCD and LCC are integrated, pre-coded and only require configuration using their respective component.  The LE External Controller is a generic component capable of creating a SSD1963 or ILI9488 display driver or a driver from a similar class of display controller. The user of the LE External Controller component use configuration options to create the necessary initialization, blitting, and backlight routines.

## Touch Driver Components

* maXTouch Controller Component
* Generic Touch Component
* Peripheral Touch Component

A basic understanding of these components are helpful when creating drivers for
other display and touch drivers.

# Driver Development Information

* [Display Driver Information](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Display-Driver-Support)
* [Touch Driver Information](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Touch-Driver-Support)

### Next Steps

* Learn about our graphics [quickstart guides](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Application-QuickStart)
