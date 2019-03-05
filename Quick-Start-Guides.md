<div style="color: red">test</div>
<font color="red">test</font>

<span style="color:blue">some *This is Blue italic.* text</span>

<span style="color:red">some **This is Red Bold.** text</span>

// resets
s { font-style: normal; } //strike-through
em { font-style: normal; font-weight: bold; } //italic emphasis

// colors
s { color: green }
em { color: blue }


## Quick Start Guides
This topic provides brief user material to enable users to get started quickly on a variety of topics.
## Creating New Graphics Applications
Covers the basic steps to create a graphics-enabled application from scratch, starting with a blank MPLAB project and finishing with a graphics application equivalent to aria_quickstart.
### Description
This tutorial provides information on how to create a new touch input-enabled graphics project using the MPLAB Harmony
Graphics Composer (MHGC). The following hardware setups are supported:
* SAM E70 Xplained Ultra board (DM320113) with High-Performance 4.3" WQVGA Display Module with maXTouch
(AC320005-4) Display (Plus ICD4 In-Circuit Debugger (dv164045), ICD4/PICKit Adapter Board (ac102015))
Getting Started
Before beginning this tutorial, ensure that the MPLAB X IDE is installed and necessary language tools as described in Getting
Started With MPLAB Harmony. In addition, ensure that the MPLAB Harmony framework is installed on a local hard drive and that
the correct version of MHC plug-in is installed within the MPLAB X IDE.
Follow the tutorial found in MPLAB Harmony Core Library Help > Creating Your First Project to first learn about the basics of
software development using MPLAB Harmony. Successfully completing the tutorial can serve as a confirmation of the software
setup.
Configuring the Hardware
SAM E70 Xplained Ultra board with 4.3” WQVGA Display
There are two programming options. The primary option is the Micro B Embedded Debugger (EDBG) port. Power to the board can
also be supplied via this connection. The secondary option is via the ICD4 debugger with the ICD4/PICKit 4 Target Adapter Board
(Power has to be provided