The vehGear.sqf file is used to set the **inventory** of **vehicles**.

To **give** a vehicle a **custom loadout** you use **[this, NAME] call VEHGEARSCRIPT**, in the **initialization field** of the vehicle, where **NAME** is the **custom text name** of the loadout.

Example:

    [this, "HUMMVEE"] call VEHGEARSCRIPT;

![example](http://i42.tinypic.com/9gfpmv.png)

# Switch structure
The vehicle gear script uses a **case switch** to separate the vehicle loadouts. A **switch** basically takes an **input** and compares it to all the **cases** until it spots a match and executes the matched loadout. The **case switch** uses **custom text names** to differentiate the loadouts.

Example: _LOADOUT is not valid code._

    switch (_type) do {
        
        case "HUMMVEE": {
            LOADOUT
        };
        
        case "UAZ": {
            LOADOUT
        };
        
    };

# Making a vehicle loadout
When making a **vehicle loadout** there are **2 approaches**, to **clean out everything** already in the vehicle, or just to **add additional** equipment to whats already inside the vehicle. To **clear out** the inventory [clearMagazineCargo](http://community.bistudio.com/wiki/clearMagazineCargo) and [clearWeaponCargo](http://community.bistudio.com/wiki/clearWeaponCargo) is used.