The briefing describes the mission scenario and all the available information prior to the mission start. 

# Switch structure
The briefing script uses a **case switch** to separate the briefings for each team. A **switch** basically takes an **input** and compares it to all the **cases** until it spots a match and executes the matched briefing. The **case switch** uses [side](http://community.bistudio.com/wiki/side) to differentiate the briefings.

Structure example: _BRIEFING is not valid code._

    switch (side player) do {
    
        case west: {
            BRIEFING
        };
    
        case east: {
            BRIEFING
        };
    
        case resistance: {
            BRIEFING
        };
    
        case civilian: {
            BRIEFING
        };
    
    };

# A team briefing