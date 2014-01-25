The briefing describes the mission scenario and all the available information prior to the mission start. 

# Switch structure
The briefing script uses a **case switch** to separate the briefings for each team. A **switch** basically takes an **input** and compares it to all the **cases** until i spots a match and executes the matched briefing.

Structure example: _BRIEFING is not valid code._

    switch (side player) do {
    
        case west: {
            
        };
    
        case east: {
            
        };
    
        case resistance: {
            
        };
    
        case civilian: {
            
        };
    
    };