The **gear.sqf** is used to give individual units custom gear. It is preferred by both mission makers and players on a server. The basic commands used are:

    ADDWEAPON("Weapon name");

This command adds the specified weapon to the unit's gear

    ADDMAGAZINES("Magazine name", # of magazines);

This command adds the number of specified magazines to the unit's gear

    ADDONBACKWEAPON("Weapon name");

This command adds the weapon to the ACE back slot on a unit's gear

    ADDRUCKMAGAZINES("Magazine name", 3 of magazines);

This command adds the specified amount of magazines to the backpack. **MUST** have a backpack on to show up.

If you want to start the mission with the weapon loaded, put the **ADDMAGAZINES** command before **ADDWEAPON**. to start unloaded, **ADDWEAPON** goes before **ADDMAGAZINES**. these can be considered **basic commands** and will be the basis of all gear additions. This will do fine as a starting point but if you have multiple **classes** or the special gear for the unit. you can group up the commands into a **#define _name_** function. the example below shows how to make said function. It is usually best to make the name in all caps.

    #define name; \
    ADDMAGAZINES("ACE_30Rnd_556x45_S_Stanag", 6); \
    ADDWEAPON("ACE_M4_C"); \
    ADDWEAPON("Binocular");

Notice how after each command there is a **\**. this indicates that the line will be included within the **#define** function. the last line indicates that is the end of the function and will not count any command after that within the function itself. make these before you add the **_type** code.

Now that we have single commands and block commands, we need to make the opening of the **gear.sqf** we start by adding the following.

    switch (_type) do {
    
    };

This tells the game that the following cases are going to be the choices available to choose from. you then want to add 

    case "name":
    {
    
    };
Now that you have a **case**, you can start adding the basic commands and the block commands. note that you only call the name of the block name without the **#define** part. you can add multiple cases within the **_type** area.

the final product should be

    switch (_type) do {

       case "name":
       {

          gear stuff goes here.

       };    

    };

within the unit's init, you need to put

    [this, "SL", "1.1 HITMAN"] call GEARSCRIPT;

the **SL** should match one of the case names. that is all you need to make a gear script with Olsen's framework 2.0