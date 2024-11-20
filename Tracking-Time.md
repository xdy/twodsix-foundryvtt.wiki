# Introduction
Twodsix has had the option to roll the in-world time for an action (e.g. skill rolls) for some time.  This feature must be enabled in settings (Advanced Ruleset Settings -> Rolls -> Show Timeframe in Roll Dialog).

<img width="660" alt="Screenshot 2024-11-20 at 8 20 15 AM" src="https://github.com/user-attachments/assets/1029cdcc-8148-458d-a37f-8931c7041096">

With version 5.12+, the system now has the ability to change the Foundry game clock and, optionally, integrate with the module [Simple Calendar](https://foundryvtt.com/packages/foundryvtt-simple-calendar) and/or [SmallTime](https://foundryvtt.com/packages/smalltime)

# Choosing a Timeframe
To include a timeframe for a roll, the time units (e.g. seconds, days) must be selected for the roll.  If left blank (`---`), then no timeframe is included with the roll.

<img width="404" alt="Screenshot 2024-11-20 at 8 26 45 AM" src="https://github.com/user-attachments/assets/3ff2d660-84bc-453f-8d44-fd9eef852f0b">

# Automatically Incrementing In-world Time
The in-world game time can be changed automatically based upon the results of the timeframe roll.  There is a ruleset setting to enable this new feature (Advanced Ruleset Settings -> Rolls -> Automatically Advance Game Time).

<img width="656" alt="Screenshot 2024-11-20 at 8 36 16 AM" src="https://github.com/user-attachments/assets/c4aa9f3e-043d-4918-9d3f-3125b1391c90">

If the [Simple Calendar](https://foundryvtt.com/packages/foundryvtt-simple-calendar) module is installed, Twodsix will change the time using that modules API.  Otherwise, the general Foundry VTT game time is incremented by the results of the roll.  This makes Twodsix compatible with other time tracking modules, such as [SmallTime](https://foundryvtt.com/packages/smalltime).

Please note that Foundry VTT does not have the native ability to show/display the in-game time.  You must use some type of module to interact with the game time.