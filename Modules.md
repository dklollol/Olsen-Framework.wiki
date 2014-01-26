The module system has been introduced to make it easier to control the **features** of your mission and have a **complete overview**.

# modules.sqf
The modules.sqf file controls which modules are enabled for the mission. To **add** a module **ADDMODULE(NAME)** is used and to **disable** a module you can simply put **`//`** in front of the **ADDMODULE** line.

Example:

    //ADDMODULE("time sync");
    ADDMODULE("start text");
    ADDMODULE("safe spawn");

# Module structure


## init.sqf

## settings.sqf

# Making your first module