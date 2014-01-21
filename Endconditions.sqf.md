The end conditions are checks to see if the mission has been completed. Stock these checks only run every **60 seconds**, to reduce server stress and to make sure the mission does not end immediately. But the **checking rate** can be changed in the sleep at the end of the file.

Example:

    sleep (60);

# Ending the mission
To end the mission **ENDMISSION(TEXT)** is used, where **TEXT** is the text displayed on the top of the **end screen**. You can see an example of the **end screen** and read more about it here: [End screen](https://github.com/dklollol/Olsen-Framework/wiki/End%20screen).

Destruction example:

    if (!(alive UAZ)) exitWith {

        ENDMISSION("BLUFOR has destroyed the UAZ");

    };
_If the UAZ is dead, then the mission ends with "BLUFOR has destroyed the UAZ"._

# Linking conditions

# Destruction condition

# Causality condition

# Area condition

# Waypoint condition

# Item condition