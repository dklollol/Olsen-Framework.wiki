The module system has been introduced to make it easier to control the **features** of your mission and have a **complete overview**.

# modules.sqf
The modules.sqf file controls which modules are enabled for the mission. To **add** a module **ADDMODULE(NAME)** is used and to **disable** a module you can simply put **`//`** in front of the **ADDMODULE** line. The **NAME** has to correspond with the modules **folder name**.

Example:

    //ADDMODULE("time sync");
    ADDMODULE("start text");
    ADDMODULE("safe spawn");

# Module structure
The modules are compiled and called in their own environments so there is no **danger** of addressing other **local variables**. 

The **name** of the module is dictated by the **folder name**.

## Design convention
The module can contain **anything** but there are **2 files** in the module that have to follow the module design convention:

### init.sqf
The init.sqf is the **start** of the module, from here **anything** is possible, but it has to begin with `#include "settings.sqf"` **if** there is


### settings.sqf