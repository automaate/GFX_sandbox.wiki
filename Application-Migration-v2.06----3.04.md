# Summary - ALPHA
This topic guide is to help migrate a graphics application from MPLAB Harmony v2.06 to MPLAB Harmony v3.04.

# Description
Customers typically want to take advantage of functionality that is new in MPLAB Harmony Graphics Suite 3.04 and its  dependencies in CSP, Core.  Making these types of changes to your app for a new version of the MPLAB Harmony Graphics Suite is typically referred to as migration. If you created your app using an earlier version of the MPLAB Harmony Graphics Suite, you can generally upgrade to the latest version MPLAB Harmony Graphics Suite. However, some changes in the MPLAB Harmony Graphics Suite require changes to your code. 

## Key steps

>rename system_config to config
>  * run mplabx
> * remove all project include paths
> * remove all project file folders for system_config, framework, and app. Save app.c to app.c.bak
> * launch mhc. Reconfigure paths to Harmony 3 root
> * load Board Support Packages, load Graphics template
> * Generate project
> * Compile and run


## Opening project with new MPLAB X version

> This will upgrade the project to the current project version
> Would you like to continue?
> If you choose Yes, the project will be upgraded to the current version and the project can no longer be opened with the earlier version of the IDE.


## Loading MPLAB Harmony 3 Configurator Errors

> MPLAB Harmony configurator could not find required files in this project configuration
>
> This project configuration may not have been created with the MPLAB Harmony Configurator New Project Wizard or it has been incorrectly modified in some way.

> MPLAB HArmony Launcher
>
> Active Project Information:
> Launch is greyed out

Need to *Reconfigure Paths*, and then select MPLAB Harmony Project Path


## Migration resources

Review the following before you migrate your app from earlier versions of the MPLAB Harmony Graphics Suite 2.06:

* See Versions and Dependencies to understand the MPLAB Harmony version underlying each version of the MPLAB Harmony Graphics and to review guidelines for targeting your apps successfully.

* Review Application Compatibility to find out about runtime and retargeting changes that might affect your app and how to handle them.

* Review What's Obsolete or Deprecated in the suite to determine any types or members in your code that have been made obsolete, and the recommended alternatives.

* See What's New for descriptions of new features that you may want to add to your app.

