# **MPLAB® Harmony Graphics Suite**
This resource provides a brief overview of MPLAB® Harmony Graphics Suite.
***
## Introduction
MPLAB® Harmony Graphics Suite is an extension of the MPLAB® ecosystem for creating embedded graphic firmware solutions. [Supported Platforms](https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/device_support) include PIC32 and SAM Family devices.

## License

MPLAB® Harmony Graphics Suite is available for free. For information on what is included within the framework and their release versions please read "Release Notes".

## Description

![Microchip Technology](images/graphics_suite.png)

MPLAB® Harmony Graphics Suite is not just a User Interface (UI) builder. It is a rich integrated development environment which shortens your time to market when building a complete graphical solution on PIC32 or SAM devices. It contains a Graphics Library written in C language, MPLAB Harmony Drivers and Hardware abstraction code, a Graphical User Interface (GUI) Designer, and a Configurator. The suite produces code that can be compiled any standard compliant C compiler.

## Designer
MPLAB® Harmony Graphics Suite has its own integrated GUI design tool, named MPLAB®Harmony Graphics Composer (MHGC).  It is used to design and build graphical user interfaces (GUIs) from widgets contain in the graphics library. With its what-you-see-what-you-get editor a complete layout can be created and managed. 
MHGC is contains a number of integrated tools which support the collaboration workflow between designers and developers to help create quick to market solutions. MHGC is tightly coupled with the Aria User Interface Library to facilitate rapid prototyping and optimization of the application's graphical user interface (GUI). MPLAB® Harmony Graphics Suite's MHGC tool contains the following GUI designer features:
* Widget Layouts
* Asset and Image management
* Language Localization
* Strings and Fonts
* Event Management
* Palette Management 
* Heap Estimation

## Graphics Library
Graphics is made available through the Aria and Legado middleware libraryes. Both libraries are raster paint engines which support the drawing of the UI design on display modules using specific display controllers. Legado's value is performance. The library contains the following components:

### Images
The graphics library supports reading, decompression, and rendering of JPEG, PNG, and RAW, image formats.

### Internationalization
The graphics library usages Unicode for the encoding of displayable text strings. It supports the adaptation of text to different language with re-engineering based upon translation.

### Layers
The graphics library supports multiple display layer platforms. The graphics library contain infrastructure that help separate UI components onto to individual layers of a display controller.

### Acceleration
The graphics library supports a Graphics Processor Unit (GPU) platforms. The graphics library contain a hardware abstraction layer that helps to integrate hardware acceleration into applications.

## Drivers
MPLAB® Harmony Graphics Suite provides interfaces for low-level hardware communication, API for display controller, GPU processor, touch screen controller, and camera controller communication. The Driver feature contains the following components:
### Display Controller Driver
MPLAB® Harmony Graphics Suite Drivers supports a wide range of displays, with a focus on LCDs. From QVGA to WVGA. It support multi-layer display controller, OLED, SPI, and parallel interfaces.

### GPU Driver 
MPLAB® Harmony Graphics Suite Drivers support for the PIC32MZ DA 2DGPU and the SAM GFX2D peripheral graphics accelerator.

### Touch Screen Driver
MPLAB® Harmony Graphics Suite Drivers provides single, two-touch, and gesture support on maXTouch controllers.

### Camera Driver

MPLAB® Harmony Graphics Suite contains the following graphics driver components:

## Configurator
MPLAB® Harmony Graphics Suite configurator component supports the configuration and generation of the code from the designer, graphics library, and drivers. It produces custom code specific to the needs of a project. It provides a data setting environment to help binds modules, peripherals, widgets, memory, assests together to a final application for compilation.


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


![Microchip Technology](images/graphics_suite.png)


![Microchip Technology](images/Important%20Star.png)
**Important!**
The [gfx repository](https://github.com/Microchip-MPLAB-Harmony/gfx) repository contains the files for MPLAB Harmony Graphics quickstart applications, drivers, tools, libraries and templates. These features include our fully featured graphics editor "Graphics Composer" and the integrated graphics library "Aria".  The [gfx_apps repository](https://github.com/Microchip-MPLAB-Harmony/gfx_apps) contains the more extensive set of highly integrated graphics applications.

Due to distribution streamlining, the MPLAB Harmony Graphics applications are split betweeen two repositories.
Quickstart applications, such as [aria_quickstart](https://bitbucket.microchip.com/projects/MH3/repos/gfx/browse/apps/aria_quickstart/firmware), can be found under the **apps folder** in Harmony **gfx** repository.
Highly integrated graphics applications reside under the **apps folder** of the Harmony **gfx_apps** repository.

Each application example details the requirements, block diagram, hardware utilization and operation instructions in our [help_harmony guide](https://github.com/Microchip-MPLAB-Harmony/gfx/tree/master/doc). Often these integrate various technologies including interface methods (external controller, controllerless, integrated controls), ports (parallel or SPI serial), displays (small OLED to WVGA+), and other features like external memory assets and RTOS. Most applications have more than one processor family and hardware configuration example.

Although each application can run stand-alone from within their respective repository, the use of MPLAB Harmony
Configurator and its code regeneration feature require the presence of other Harmony repositories.
For information on Harmony repository dependencies, please refer to the Software Requirements section of
[Graphics Release Notes](https://github.com/Microchip-MPLAB-Harmony/gfx/tree/master/doc).












"Device Family Support":https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/device_support

"Harmony Configurator v3 User Guide":https://github.com/Microchip-MPLAB-Harmony/mhc/wiki

"Create Your First Peripheral Library Project with Harmony 3":https://github.com/Microchip-MPLAB-Harmony/Microchip-MPLAB-Harmony.github.io/wiki/Create-your-first-peripheral-library-(PLIB)-project

# **Graphics Overview**
This topic provides a brief overview of graphics and MPLAB Harmony support for graphics.
***
### Description
This distribution package contains a variety of graphics-related firmware projects that demonstrate the capabilities of the MPLAB Harmony Graphics.

![](https://github.com/automaate/GFX_sandbox/blob/master/images/Important%20Star.png)
**Important!**
The [gfx repository](https://github.com/Microchip-MPLAB-Harmony/gfx) repository contains the files for MPLAB Harmony Graphics quickstart applications, drivers, utilities and templates. The [gfx_apps repository](https://github.com/Microchip-MPLAB-Harmony/gfx_apps) contains the full support set of graphics applications.

Due to distribution streamlining, the MPLAB Harmony Graphics applications are split betweeen two repositories.
Quickstart applications, such as [aria_quickstart](https://bitbucket.microchip.com/projects/MH3/repos/gfx/browse/apps/aria_quickstart/firmware), can be found under the **apps folder** in Harmony **gfx** repository.
Non-quickstart graphics applications reside under the **apps folder** the Harmony **gfx_apps** repository.
Although each application can run standalone from within their respective repository, the use of MPLAB Harmony
Configurator and its code regeneration feature require the presence of other Harmony repositories.
For information on Harmony repository dependencies, please refer to the Software Requirements section of
Graphics Release Notes.


## Graphics Basics

***

This topic covers key concepts in graphics.
## Description
For someone new to graphics, this section provides definitions of basic concepts found in most discussions of graphics.
* **Pixel**: A pixel is a physical point in a raster image, or the smallest addressable element in an all points addressable display device. The number of pixels per inch (PPI) is a metric for how finely the image is displayed:

![](https://github.com/automaate/GFX_sandbox/blob/master/images/gfx_ovr%20Pixels%20Per%20Inch.png)

* **Primitive**: A primitive is a basic building block for drawing to the screen: e.g. point, line, arc, circle, bar. Widgets are created by assembling multiple primitives.
* **Widget**: A widget is a graphical object that is used to convey information or provide user input to the system.
Examples of Widgets in MPLAB Harmony Graphics are: 

![](https://github.com/automaate/GFX_sandbox/blob/master/images/gfx_ovr%20example%20widgets.png)

* **Font**: A set of type or characters of one style and size, for example:

https://github.com/automaate/GFX_sandbox/blob/master/images/gfx_ovr%20font%20examples.png

* **Glyph**: A pixel representation of an individual character in a given typeface, such as Times New Roman or Arial. On a computer a Font is a digital collection of glyphs for a given typeface.
* **BLIT**: Bit Block Transfer, a data operation that combines two or more bitmaps using Boolean functions. An example BLIT would
* be to add an animated object (sprite) on top of a background image while ignoring the background (black) pixels in the sprite’s
* bitmap.
* **Layer**: The objects of a graphics design can be organized into a hierarchy with child objects inheriting properties from a parent object, which can also a child of another parent object higher in the hierarchy. Every design in MPLAB Harmony Graphics has a Layer0. Additional layers can be added in the Tree View panel to provide overlapping layers of objects which are all children of their parent layer.
* **Sprite**: A small two-dimensional bit map that is added to a larger scene. Typically, sprites are used to simulate movement by quickly erasing a prior drawing and redrawing the sprite in a slightly different position.
* **Display Resolution or Resolution**: The number of distinct pixels in each dimension that can be displayed. It is usually quoted in width x height in units of pixels.
* **Alpha Blending**: A graphical technique which blends pixels of overlapping widgets together instead of overwriting one with another. Alpha blending ranges from fully transparent (invisible) to fully visible (blocking all beneath).
* **Color Depth**: The number of bits required to represent the color of a single pixel. It is expressed as bits per pixel (bpp). Typical bits per pixel are 8, 16, 24, and 32.
* **Color Model, RGB**: The RGB Color Model is an additive color model in which red, green, and blue light are added together in various ways to reproduce a broad array of colors. Colors are expressed as a triplet (RGB) (Source: Wikipedia).

Examples of color models are:
* **RGB 565** (16 bpp, Red: 5 bits, Green: 6 bits, Blue: 5 bits)
* **RGBA 8888** (32 bpp, Red: 8 bits, Green 8 bits, Blue: 8 bits, Alpha: 8 Bits)
* **Graphics Controller**: The peripheral of a processor or separate device responsible for driving the pixel data to the display.
* **Frame Buffer**: The block of memory that stores the pixel data to be transferred to the screen. A Frame Buffer can be thought of
* as a copy of the display’s pixel values.
* **Graphics Processor**: A dedicated hardware within the microcontroller designed to accelerate updating the frame buffer for primitives such as lines and rectangles and for bit block transfers (blits).

Here is an example Display Hardware Block Diagram:

## Why Graphics?
A brief discussion of why graphics has become increasing important to modern embedded systems.
### Description
The arrival of smartphones, with feature-rich graphics, easy-to-use touch interface, and an intuitive interface has changed user expectations for all manner of products, from coffee makers to industrial control panels. Users expect an intuitive self-explanatory touch-enabled user interface with rich colors and crisp industrial design esthetics even in the simplest of products. Simple gestures like swiping and the pinch zoom are all part of the touch interactivity lexicon. When compared to as recent as a decade ago, modern embedded graphics is on another level of sophistication.
To standout in a crowded market, adding graphics to a full-color display with touch has become a necessity.
Every Graphical User Interface (GUI) involves some combination of three elements: images, text and geometric shapes. The use of fonts allows customization of text. Image formats such as JPEG or PNG may be used in-lieu of raw uncompressed pixels images, depending on the demands of the application. The capability to draw simple geometric shapes like circles and rectangles by the graphics library trades CPU cycles for storage and memory space.
To manage all three elements, a modern graphics library uses parameterized data structures called widgets. Widgets may also be touch-interactive elements such as buttons, slider bars, or list wheel. Widgets are grouped into screens. Whether widgets are drawn in front or behind (the z-order) within the screen must be managed as well. (A goal of any well designed and organized GUI is to minimize pixel redraws that can occur when objects overlap).
To build screens using widgets, a what-you-see-is-what-you-get (WYSIWIG) design tool is essential. The GUI design tool should provide a pixel-exact representation of screen objects and provide quick iterations of object edits.
There are many dimensions to a good Graphical User Interface Design:

* **Language** – The GUI should support the user’s language.
* **Graphics** – The GUI should have a modern, fresh look and be simple, complete, easy to understand.
* **Motion** – When motion is used in the design, what does it signify? Is it merely for entertainment? Or does it provide additional
* **information** to the user?
* **Information Design** – What information is the GUI communicating to the user? Is this information easy-to-understand and use?
* **Interface Design** – How can the user manipulate the interface to accomplish useful tasks?
* **Interaction Design** – How does the underlying software/firmware respond to user inputs? Do these responses improve or detract from the user’s experience?
* **Programming** – How is the GUI implemented in the application? Is the implementation robust and error free?

There are several trends in today’s User Interface designs that can help keep a GUI design modern and fresh looking:
* **Seamless Interface** – Minimize screen transitions. Bring up needed content without changing the application’s display or showing a lot of redraws. (Supported by double buffering, layers, mask colors.)
* **Typography** – Big font headlines in combination with smooth animation is trending. It provides an eye-catching design without using additional content. (Supported by flexible font management tools which minimize the memory footprint of fonts and strings.)
* **Gradient Transitions** – Smooth transitions from one gradient background to another to signify a specific action provides a very engaging user experience. (Gradient widget available.)
* **Custom Illustrations** – Quality illustrations (graphics) in a unique style brings a better user experience and can keep the user coming back for more. If the illustrations look interesting, then users will expect to find even more of interest behind the interface. (Flexible support for images in multiple formats. Image compression supported.)
* **Video** – Videos in a format that complements the look and feel of the GUI adds interest and can communicate complex ideas to the user. (Harmony 2 video demonstration examples. To be ported in future Harmony 3 release.) Strong Focus on the User Experience (UX) – Combine ease of use with a clean and convenient user interface. Don’t trade effectiveness for beauty. (Design iterations are fast and easy. User feedback can easily be added to any design.)
* **Interaction** – Each interactive element in the design should provide immediate and smooth feedback to the user. (Event Management tool supports design of effective user interface.)
* **Soothing Colors** – Give preference to a GUI palette with a calm pastel colors and avoid bright colors. (Flexible color schemes can be customized for a desired look and feel.)

## Why use MPLAB Harmony Graphics?
Why use MPLAB Harmony Graphics?
### Description
Here are the prime reasons in using the MPLAB Harmony Graphics solution:
* It’s Good
* It’s Fast
* It’s Free.
### It's Good
MPLAB Harmony Graphics is a good graphics development environment.
### Description
The Screen Designer tool provides an exact representation of the graphical design, eliminating the Tweak/Generate/Build/Load/Run iterative cycle needed when the physical display was the only way to see the design.
It has the best multi-language font and string support of any available graphics suite. It is essential in today’s world-wide market that adding localization features be straight forward and quick. Strings are stored as an array of pointers to a glyph look up table rather than an array of glyphs, greatly reducing the cost of multi-language support using non-ASCII encoded fonts, such as necessary to support Chinese or other languages with non-Roman alphabets.
A full set of internal tools is provided to manage all the assets needed to build a GUI, including fonts, strings, and images. Images can be imported into the application in one format and stored in an alternate format. Images can be compressed to trade off smaller memory footprint for more image processing.
The memory footprint of all assets can be optimized using the Memory Configuration tool. For example, this tool enables applying image compression or format translation to the image assets that use up the most memory. The Heap Estimator tool estimates heap usage for all the widgets and image decoders used the application, thereby minimizing wasted memory from a heap allocation that is too big.
Support for multiple graphics layers and double buffering is built-in to the tool suite and can be enabled using a few mouse clicks. Animation using “sprites” is easily accomplished using double buffering. Video is also supported. Support for both on-chip and off-chip display drivers is provided.
It supports color encoding schemes from 8 bits per pixel using an 8-bit global look up table (LUT) to 32 bits per pixel (32-bit RGBA (Red/Green/Blue/Alpha Blending)). Using the global LUT replaces every pixel color value in frame buffers and images with just one byte that addresses a location in the global palette look up table. The Global Palette tool optimizes LUT values based on the images and color schemes used in the design to minimize “posterization”. Using the Global Palette LUT allows double buffering on small memory devices, thereby greatly improving graphics performance.
Multiple widget Color Schemes are supporting, allowing easy and low overhead customization of the GUI’s look.
Critical to building an effective GUI is managing application events, such as touches or swipes. The Event Manager tool supports events within the graphics stack and between the graphics stack and the application layer. In many cases, especially for events from one graphics widget to another, the Event Manager tool eliminates the need to write any code. In most other cases an event code template is built by the Event Manager that can be customized to fully implement the required GUI behavior.
MPLAB Harmony Graphics provides a full set of graphical design elements (aka Widgets):

| Widget  | Description | Application Example |
| ------------- | ------------- |------------- |
| Arc  | A graphical object in the shape of an arc.  | aria_showcase_reloaded|
| Bar Graph| A graphing widget that shows data in categories using rectangular bars. |aria_showcase_reloaded aria_weather_forecast|
|Button | A selection box with Checked and Unchecked states, plus associated events. |aria_benchmark aria_showcase aria_quickstart aria_weather_forecast|
|Check Box|A selection box with Checked and Unchecked states, plus associated events.| aria_showcase_reloaded|
|Circle |A graphical object in the shape of a circle.||
|Circular Gauge|A circular widget that operates like a gauge, where the hand/needle position indicates a value. |aria_showcase_reloaded|
|Circular Slider| A circular widget that can change values based on external input like touch.| aria_showcase_reloaded|
|Draw Surface|A container with a callback from its paint loop. A Draw Surface lets the application have a chance to make draw calls directly to the HAL during LibAria's paint loop.| |
|Gradient |A draw window that can be associated with a gradient color scheme. This allows for color variation on the window.|aria_showcase (background)|
|Group Box| A container with a border and a text title. With respect to functionality, a group box is similar to a window. ||
|Image| Allows an image to be displayed on screen. | aria_benchmark aria_showcase aria_quickstart  aria_weather_forecast|
|Image Plus| An improved Image widget. The image can be resized (aspect ratio lock is optional). The widget can be set to accept two-finger touch input.||
|Image Sequence| A special widget that allows image display on screen to be scheduled and sequenced using a timer.|aria_showcase|
|Key Pad |A key entry widget that can be designed for the number of entries divided as specified number of rows and column entries. The widget has a key click event that can be customized. |aria_showcase|
|Label |The name says it all. |aria_benchmark aria_showcase aria_quickstart aria_weather_forecast|
|Line|A text display widget. A Text Field widget should be used instead when user input is needed. ||
|Line Graph|A graphing widget that shows data in categories using points and lines. |aria_showcase_reloaded aria_weather_forecast|
|List Wheel|Allows multiple radial selections that were usually touch-based selections and browsing. |aria_showcase|
|List| Allows making lists of text and image items. The list contents, number of items, and the sequence can be managed through its properties.||
|Panel| A container widget that is a simpler alternative to DrawSurface as it does not have the DrawSurface callback feature.|aria_benchmark aria_showcase|
|Pie Chart| A graphing widget that shows data entries as sectors in a circle. |aria_showcase_reloaded|
|Progress Bar| Displays the progress pointer for an event being monitored through the "Value Changed" event in the Properties Editor.||
|Radial Menu| A set of button widgets grouped together. Only one button in a group can be active. |aria_showcase|
|Radio Button| A set of button widgets grouped together. Only one button in a group can be active. |aria_showcase|
|Rectangle|The name says it all.||
|Scroll Bar| Intended to be used with another relevant widget such as the List Wheel to scroll up and down. It has a callback each time the value is changed. The callback allows users to trigger actions to be handled on the scroll value change event.||
|Slider |Can change values with an external input such as touch. Event callbacks on value change are also available through the Properties Editor.|aria_showcase|
|Text Field|Text input can be accepted into the text field from an external input or from a widget such as  keypad.|aria_showcase|
|Touch Test| Allows tracking of touch inputs. Each new touch input is added to the list of displayed touch coordinates.| aria_showcase|
|Window |A container widget like the Panel but has the customizable title bar.||

### It's Fast
It’s fast to market, minimizing development time. It produces very fast graphics on processors.
### Description
It produces fast graphics on target (PIC32 or SAM) processors, minimizing the processor resources and processing bandwidth dedicated to graphics. This provides smaller footprint designs and lowers BOM costs.
Unlike 3rd party graphics tools, it is deeply embedded and tightly coupled with the existing development tools (MPLAB X, Harmony, MPLAB Harmony Configurator).
With 3rd party tools each step in the graphics development is outside of the development environment (e.g. MPLAB X) and the code must be assembled manually:

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20%203rd%20Party%20Design%20Flow.png)

This process takes more time and is subject to user error because of the manual assembly of all the code developed by the tools outside of MPLAB X. Typically, the development of a graphical user interface (GUI) is a highly iterative process, requiring many loops through the process shown above before converging to the final GUI design. The faster the loop time of each iteration the faster the final design.
All MPLAB Harmony Graphics tools are tightly integrated into the MPLAB X/Harmony/MPLAB Harmony Configurator tool suite. The only place for manual software changes is in the application code of the project, everything else is automated and free from user error:

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20Harmony%20Design%20Flow.png)

The Aria Graphics Library is optimized to exploit MPLAB Harmony Graphics capabilities. It’s not a one-design-fits-all processors library, it is focused solely on PIC32 or SAM. Thus, it can take full advantage of PIC32 or SAM features, such as the 2D Graphics Processing Unit (2D GPU) and built-in display controller when these features are available in the target processor.
The available graphics application examples provide optimized graphics designs that wring the maximum graphics performance out of each target processor. Advanced Topics in the documentation discuss additional performance-enhancing techniques, such as “Draw Pipeline Options” and “Improving Touch Performance with Phantom Buttons”.

### It's Free
No up front development costs or royalties!
### Description
There are no up-front costs and MPLAB Harmony Graphics is royalty-free for use in all PIC32 products. Full source code is available in each release of MPLAB Harmony. There are no restrictions on user customization of this source code. Finally, it works with the free version of the XC32 compiler so no additional investment in compiler upgrades is needed.

### How Does MPLAB Harmony Graphics Work?
A brief description of how MPLAB Harmony Graphics works.
### Description
Conceptually, MPLAB Harmony graphics can be partitioned into two parts: the development architecture and the application code architecture:

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20PIC32%20Graphics%20Architecture.png)

During graphics development the MPLAB Harmony Graphics Composer (MHGC) suite is launched from the MPLAB Harmony
Configurator (MHC). MHC supports the basic setup of the application’s code, including system clock setup, selection and configuration of drivers, and display setup (displays and display drivers). MHGC supports the design of the application’s graphics, including asset (fonts, strings, images) management. The setup of color schemes and widgets is supported by MHGC.
The MPLAB Harmony Graphics Composer (MHGC) supports designing a graphical user interface (GUI) using a graphical drag
and drop interface in the Screen Designer tool. MHGC configures all the code needed to initialize, configure, and manage an Aria library context. Then MHC can generate the code.
MHGC tools include:
* WYSIWYG GUI editor – Enables drag and drop capability to visualize the design.
* Tree Manager – Enables the user to select the drawing priority and establish parent / child relationships so that objects (widgets)
* can be grouped as desired.
* Event Manager – Enables the user to customize the experience of touch and logical (application) events and to interact with
* graphical attributes.
* String and Font Managers – Used to input strings in multiple languages for potential reuse, and optimization of fonts and memory
* requirements.
* Image Manager - Enabling palette, compression, format changes, and editing of images without external tools.
* Resource Manager – Tabulated totals of memory usage for images, fonts and other elements used within the graphics design. These can be used to optimize a specific design to fit within a given device’s Flash memory.

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20App%20Code%20Architecture.png)

Aria User Interface Library – This library provides the capability for interface generation, management, and interaction. It provides the building blocks for constructing a user interface in the form of “Widgets” or user interface elements. These consist of things like buttons, check-boxes, images, etc. This library also handles user interaction events for things like touch actions.
For more information, see MPLAB Harmony Graphics Composer Suite > Aria User Interface Library.
Graphics Utilities Library – This library is primarily responsible for managing and decoding assets such as images, fonts, and strings. It provides the means for interacting with asset data, complex data decoding, data decompression, and string asset look-up. It also abstractly handles accessing external memory sources during asset decoding.
Hardware Abstraction Layer (HAL) – Provides a standard software interface between the Aria User Interface Library (or a future 3rd Party Graphics Library) and graphics hardware (Display Driver and Graphics Processing Unit (GPU)). The HAL supports graphics buffer management, the graphics render pipeline, and graphics primitive algorithms.

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20Aria%20Lib%20vs%203rd%20Party%20for%20HAL.png)

The HAL supports a seamless integration of a Graphics Processing Unit (GPU) by via a standardized application interface that can switch between using a GPU for a hardware implementation of graphics primitives and a software implementation of the same primitives.
For more information, see MPLAB Harmony Graphics Composer Suite >Hardware Abstraction Layer (HAL).
Third Party Graphics Library (Future Upgrade) – The third-party library can be used with the Harmony framework to perform the graphics operations if desired by the user. The third-party library has access to the Hardware Abstraction Layer (HAL), which has been configured to supply the frame buffer to be filled in by the third-party graphics library.
Touch Driver – Supports capacitive or resistive touch interface on the display.
Graphics Controller Driver – Software that talks directly to hardware. Multiple drivers for internal, external and no-controller options are available. These can be customized with the new Display Manager interface. No other software in the stack should have hardware access.
Graphics Accelerator Driver- Software that interfaces with graphics accelerator hardware. (If available.)

### Example Graphics Projects
Example projects showing MPLAB Harmony Graphics in action.
### Description
The aria_benchmark Demonstration
This application presents frame update rate metrics on the various rendering operations in the Harmony graphics library.

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20aria_benchmark%20screen.png)

The aria_showcase Demonstration
This demonstration provides a subset of capabilities offered by the Aria Graphics Library using Low-Cost Controllerless (LCC)

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20aria_showcase%20screen.png)

The aria_showcase_reloaded Demonstration
This application showcases the circular and graphing widgets – arc, circular slider, circular gauge, pie chart, bar graph, line graph.
These widgets are available and ready-to-use using the Harmony Graphics Composer suite.

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20aria_showcase_reloaded%20screen.png)

The aria_quickstart Demonstration
This demonstration provides a touch-enabled starting point for Aria Graphics development.

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20aria_quickstart%20screen.png)

The aria_weather_forecast Demonstration
This demonstration provides a practical single-layered single-buffered application using the Aria User Interface Library.

![](https://github.com/automaate/GFX_sandbox/blob/master/images/GFX_OVR%20aria_weather_forecast%20screen.png)

### Next Steps
Recommendations for what to do next.
### Description
Here are some recommendations for what to do next:
* Learn how to create a Harmony 3 compliant project from scratch. (See MPLAB Harmony Core Help > Creating Your First Project in Harmony)
* Learn how to create a Harmony 3 compliant graphics project from scratch. (See MPLAB Harmony Graphics Library Help >
Quick Start Guides > Creating New Graphics Applications)