# ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png) Touch Driver Support

MPLAB Harmony Graphics Suite contains the following touch screen driver support:
* Micrchip maXTouch® touch screen controllers
* Generic touch screen controllers (SSD1963, ili9488)
* Peripheral touch controller
* Resistive touch

## Microchip maXTouch controller driver
The Suite contains integrated support for Microchip’s maXTouch® Touchscreen Controllers. The driver
is pre-coded and can be configured for various display sizes. No code is required.

It uses a i2C interface for communication in conjunction with a GPIO input for CHG
line interrupt-style touch notification.


# ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png)
It supports
an I2C connection to the touch controller and Interrupt call
# ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png)

# Generic touch screen controllers (SSD1963, ili9488)

The Suite also contains support for specfic classes of third-party external touch controllers.
The code for these controllers are generated from configuration input through MHC's Generic Touch Driver
component. The user supplies

**Generic Touch Controller Driver Generator** can be used to generate driver
for certain third-party touch controllers:
* Uses I2C interface for setup and reading touch data
* Uses [Command] + [Data] writes for initial setup
* Sends an interrupt signal for valid touch
* Touch Event and Position data can be obtained in a single atomic I2C read transaction


![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png)


## Using the Generic Touch Controller Driver Generator

1. Add the driver component to the project like a regular Touch Controller driver
Input > Generic Touch Controller

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/touch_driver_gtc.png)

2. Add and connect the I2C Driver and the appropriate Peripheral Library for I2C
Add Input System Service Component

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/touch_driver_gtc_i2c.png)


## Configuring the Generic Touch Controller Driver Generator

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/touch_driver_gtc_config.png)

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/touch_driver_gtc_config2.png)


## Generated Generic Touch Controller Driver

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/touch_driver_gtc_options.png)


## Generating a Stub Touch Controller Driver

If the target touch controller has an unsupported touch data format, set Generate Touch Data Function to ‘Stub’

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/touch_driver_gtc_event_settings.png)


This will generate an empty drv_touch_process_data() definition that must be completed manually.

![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/touch_driver_gtc_process.png)


The function must extract the touch event and position from the touch data and call the appropriate SYS_INP_Inject* function.





![Note](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png) Resistive Touch is supported in Harmony 2 is currently under
development for Harmony 3

Touch-enabled graphics on maXTouch® powered Touch Display Modules
maXTouch Curiosity Pro include:
* PDA TM4301B 4.3” WQVGA Touch Module
* PDA TM5000 5” WVGA Touch Module
* PDA TM7000 7” WVGA Touch Module





***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues).
