# Menues and Widgets

**MOST menues** (excluding the OPTIONS and DEBUG menues, which are actually apps) and **pop-up boxes** (yes/no, yes/cancel, ok) are defined in `/firmware/application/ui_navigation.cpp`

The **Options menu** is actually an "app" defined at `/firmware/application/apps/ui_settings.cpp`

The **Debug menu** is defined at `/firmware/application/apps/ui_debug.cpp`

The widgets used in the UI, as **buttons, texts, checkboxes, input fields**, etc. are to be found at `/firmware/common/ui_widget.cpp`


On a side-note, I found a **touchscreen sensitivity threshold** parameter, which also may be of serious use, in the event of a low quality chinese touchscreen... see inside `/firmware/application/touch.hpp`  Line 215.

