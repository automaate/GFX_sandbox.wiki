# Get started

```eval_rst

.. toctree::
   :maxdepth: 2

   live-demo
   pc-simulator
   quick-overview
   micropython
```


**[Website](https://littlevgl.com) &nbsp; · &nbsp;** 
**[GitHub](https://github.com/littlevgl/lvgl) &nbsp; · &nbsp;** 
**[Forum](https://forum.littlevgl.com) &nbsp; · &nbsp;** 
**[Live demo](https://littlevgl.com/live-demo) &nbsp; · &nbsp;** 
**[Simulator](/get-started/pc-simulator) &nbsp; · &nbsp;** 
**[Blog](https://blog.littlevgl.com/)**


```eval_rst
this is interesting information
```

# Set-up a project

``` important::  Touchpad drivers must return the last X/Y coordinates even when the state is *LV_INDEV_STATE_REL*.
```

## Get the library

LittlevGL Graphics Library is available on GitHub: [https://github.com/littlevgl/lvgl](https://github.com/littlevgl/lvgl). 

You can clone it or download the latest version of the library from GitHub or you can use the [Download](https://littlevgl.com/download) page as well. 

The graphics library is the **lvgl** directory which should be copied into your project.


## Config file

There is a configuration header file for LittlevGL called **lv_conf.h**. It sets the library's basic behavior, disables unused modules and features, adjusts the size of memory buffers in compile time, etc.
 
Copy **lvgl/lv_conf_template.h** next to the *lvgl* directory and rename it to *lv_conf.h*. Open the file and change the `#if 0` at the beginning to `#if 1` to enable its content. 

*lv_conf.h* can be copied other places as well but then you should add `LV_CONF_INCLUDE_SIMPLE` define to your compiler options (e.g. `-DLV_CONF_INCLUDE_SIMPLE` for gcc) and set the include path manually.

In the config file comments explain the meaning of the options. Check at least these three configuration options and modify them according to your hardware:
1. **LV_HOR_RES_MAX** Your display's horizontal resolution
2. **LV_VER_RES_MAX** Your display's vertical resolution
3. **LV_COLOR_DEPTH** 8 for (RG332), 16 for (RGB565) or 32 for (RGB888 and ARGB8888). 

## Initialization

In order to use the graphics library you have to initialize it and the other components too. To order of the initialization is:

1. Call *lv_init()*

`lv_disp_buf_t` can be initialized like this:
```c
    /*A static or global variable to store the buffers*/
    static lv_disp_buf_t disp_buf;
    
    /*Static or global buffer(s). The second buffer is optional*/
    static lv_color_t buf_1[MY_DISP_HOR_RES * 10];
    static lv_color_t buf_2[MY_DISP_HOR_RES * 10];
    
    /*Initialize `disp_buf` with the buffer(s) */
    lv_disp_buf_init(&disp_buf, buf_1, buf_2, MY_DISP_HOR_RES*10);
```