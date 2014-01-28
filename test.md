The gear.sqf file is used to set the **inventory** of **unit**.

To **give** a unit a **custom loadout** you use **[this, LOADOUT, GROUPNAME] call GEARSCRIPT**, in the **initialization field** of the unit, where **NAME** is the **custom text name** of the loadout and **GROUPNAME** is the [group name](https://github.com/dklollol/Olsen-Framework/wiki/Group%20names).

Example:

    [this, "SL", "1.1"] call GEARSCRIPT;

![example](http://i44.tinypic.com/2h7kygx.png)

# Switch structure
The gear script uses a **case switch** to separate the loadouts. A **switch** basically takes an **input** and compares it to all the **cases** until it spots a match and executes the matched loadout. The **case switch** uses **custom text names** to differentiate the loadouts.

Example: _LOADOUT is not valid code._

    switch (_type) do {
        
        case "SL": {
            LOADOUT
        };
        
        case "SNIPER": {
            LOADOUT
        };
        
    };

# Making a loadout
When making a **vehicle loadout** there are **2 approaches**, to **clean out everything** already in the vehicle, or just to **add additional** equipment to whats already inside the vehicle. To **clear out** the inventory **CLEARCARGO** is used.

To **add weapons** use **ADDMAGAZINECARGO(MAGAZINE, AMMOUNT)**.

To **add magazines** use **ADDWEAPONCARGO(WEAPON, AMMOUNT)**.

Example:

    case "SL": {

        PACKIFAK(1, 0, 1);

        ADDWEAPON("ACE_Map");

        ADDWEAPON("Binocular");

        ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 7);

        ADDWEAPON("ACE_M16A4_EOT");
        
        ADDWEAPON("ACE_CharliePack");
        
        ADDRUCKMAGAZINES("SmokeShellGreen", 2);
        
        ADDONBACKWEAPON("ACE_M136_CSRS");

    };

![example](http://i41.tinypic.com/2l8w3f4.png)