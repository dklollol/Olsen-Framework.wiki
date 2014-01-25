The end screen is showed when the mission has been completed based on the [customization\endConditions.sqf](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf).

# End scenario
The end screen comes up when **ENDMISSION(TEXT)** is called from the [customization\endConditions.sqf](https://github.com/dklollol/Olsen-Framework/wiki/endConditions.sqf).

You can use **`<br/>`** to make line breaks, like pressing enter, in the end screen text.

Example: 

    ENDMISSION("BLUFOR WIN!");

# Setting up teams
The teams displayed on the end screen are configured in [customization\settings.sqf](https://github.com/dklollol/Olsen-Framework/wiki/settings.sqf) with **ADDPLAYABLETEAM(TEAM, NAME)** for **players** and **ADDAITEAM(TEAM, NAME)** for **ai's**. 

**TEAM** is the actual Arma 2 team (west, east, resistance, civilian). 

**NAME** is the **framework name** for the team, that is displayed on the end screen.

Example:

    ADDPLAYABLETEAM(west, "USMC");
    
    ADDAITEAM(east, "VDV");
    
    ADDAITEAM(resistance, "PMC");
    
    ADDAITEAM(civilian, "Utes civilians");

# Tracking vehicles
To add vehicles to be tracked by the end screen you put the following into the init of the unit on the editor. The **"vehTeam"** has to corresponding with the **framework name** of the team. 

Example:

    (vehicle this) setVariable ["vehName", "Humvee M2"];

    (vehicle this) setVariable ["vehTeam", "WEST"];

![End screen example](http://oi39.tinypic.com/2njhhev.jpg)