# ![Microchip Technology](https://github.com/automaate/GFX_sandbox/blob/master/images/mhgs.png) Application Troubleshooting

A collection of MPLAB® Harmony Graphics Suite Frequently Asked Questions (FAQs) and answers are provided for additional support on application development.

You may encounter an issue in the course of using MPLAB Harmony Graphics Suite. Many issues are resolved once you become more familiar on how MPLAB Harmony Graphics Suite works, while others might require you to dig deeper into the suite.

The following list has been compiled over the course of years of MPLAB Harmony Graphics Suite usage. If you can't find a reference to the problem you're having here, try looking in the [MPLAB Harmony Forum](https://www.microchip.com/forums/f291.aspx).

In addition to this section, specific platform FAQs are available at [MPLAB Harmony v3](https://microchipdeveloper.com/harmony3:start).

## Graphics FAQs
<details><summary>How to Migrate Resistive Touch to Harmony v2.06? </summary>
<p>

The following link provides helpful customer dialog concerning Resistive Touch.

https://www.microchip.com/forums/m1069348.aspx

If this is not helpful, [Send Feedback](https://github.com/automaate/GFX_sandbox/issues).

</p>
</details>

<details><summary>How to set laListWidget Scroll Bar Size? </summary>
<p>

https://www.microchip.com/forums/m1097504.aspx

If this is not helpful, [Send Feedback](https://github.com/automaate/GFX_sandbox/issues).

</p>
</details>

<details><summary>Can I use Focaltech FT53x6 Series Capacitive Touch? </summary>
<p>

https://www.microchip.com/forums/m1035459.aspx

If this is not helpful, [Send Feedback](https://github.com/automaate/GFX_sandbox/issues).

</p>
</details>

<details><summary>Does PIC32MZ EF support WVGA 800x480 resolution? </summary>
<p>

https://www.microchip.com/forums/m1098138.aspx

</p>
</details>

<details><summary>Why is there no graphic display on MEB-II board using PIC32MZ DA?</summary>
<p>
It is possible the display black light is not enabled (whether the driver setting or the actual pin is not hooked up).  If that is the case, the frame buffer data may be getting to the display and just not easily visible because the backlight is off.

See: [QuickStart on Multimedia Expansion Board II with PIC32MZ DA](https://github.com/automaate/GFX_sandbox/wiki/QuickStart-on-Multimedia-Expansion-Board-II-with-PIC32MZ-DA-WQVGA) for hardware configuration and pin settings.

</p>
</details>

<details><summary>Why is the display distorted on MEB-II board using PIC32MZ DA?</summary>
<p>
Verify that SYSCLK, REFCLK5, and MPLL are set appropriately for your design. For an example of default settings, see: [QuickStart on Multimedia Expansion Board II with PIC32MZ DA](https://github.com/automaate/GFX_sandbox/wiki/QuickStart-on-Multimedia-Expansion-Board-II-with-PIC32MZ-DA-WQVGA).

If these settings are not working your your device, [Send Feedback](https://github.com/automaate/GFX_sandbox/issues).
</p>
</details>

## Next Steps

If you are new to MPLAB Harmony, you should probably start with a MPLAB Harmony tutorial.

* [Getting Started with MPLAB Harmony 3](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki) 
* [MPLAB® Harmony Configurator User Guide](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)
* [Create your first peripheral library (PLIB) project](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/Create-your-first-peripheral-library-(PLIB)-project). 

If you are new to MPLAB Harmony Graphics Suite, and want to start developing applications now, you can start by going through the [Creating a New Graphics Application](https://github.com/Microchip-MPLAB-Harmony/gfx/wiki/Creating-a-New-Graphics-Application)



***

Is this page helpful? Send [feedback](https://github.com/automaate/GFX_sandbox/issues).