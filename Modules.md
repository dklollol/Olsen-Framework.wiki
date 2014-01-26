The module system has been introduced to make it easier to control the **features** of your mission and have a **complete overview**.

# modules.sqf
The modules.sqf file controls which modules are enabled for the mission. To **add** a module **ADDMODULE(NAME)** is used and to **disable** a module you can simply put **`//`** in front of the **ADDMODULE** line. The **NAME** has to correspond with the modules **folder name**.

Example:

    //ADDMODULE("time sync");
    ADDMODULE("start text");
    ADDMODULE("safe spawn");

# Module structure
The module is **compiled** and **called** in their own environments so there is no **danger** of addressing other **local variables**. The **name** of the module is dictated by the **folder name**.

## Design convention

### init.sqf
The init.sqf is the start of the 

### settings.sqf

# Making your first module