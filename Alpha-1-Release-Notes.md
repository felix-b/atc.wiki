## What to expect

- Requirements: Windows 10 (7+ should be OK but not tested), X-Plane 11.50
- Scenario: basics of IFR/airline operations at the user's departure airport (from cold & dark to takeoff)

#### Getting started

- Download and install the plugin [as explained here](https://github.com/felix-b/atc#getting-started).
- Start flight at a gate in a towered airport that has WED taxiways 
  - Starting cold & dark is recommended for the complete experience 
  - If it doesn't work at your favorite airport, try one of these: KJFK, YBBN, KMIA, KORD, KSEA

#### User's flight

- **Filing flight plan** from an .fms or .fmx file in X-Plane's `Outputs/FMS Plans` directory
  - If filing an .fmx flight plan (which is Zibo-specific format), and the plan specifies flight number in the format `ABCnnnnn` where `ABC` is an ICAO airline code (and `nnnnn` is anything else), the plugin will pick the correct airline callsign for the flight. For example, flight no. `QFA737` will get callsign `Quantas 737`.
  - If you've just saved a flight plan to a file, it won't appear in the menu - first choose the "Reload list" option, then go to the menu again.
- **Transmissions to ATC** are predefined and available through the plugin menu ("ATC ACTIONS > ...")
  - The menu only shows transmissions relevant at the moment
  - Before transmitting, tune COM1 to the appropriate frequency (and wait for your turn to talk)
    - You can tune COM1 on your radios, or let helper options in the menu change the frequency for you (e.g. "COM1 NNNN GND", where NNNN is the ICAO code of the airport).
- **Request IFR clearance**: will provide clearance according to your flight plan, with a unique squawk code. The destination and the SID are from the flight plan. Weather, altimeter, initial climb, and further clearance is a mockup data.
- **Request push and start**: will always be approved. In the push instructions, the expected runway is real, the rest is a mockup.
- **Request taxi**: will provide real taxi instructions to the departure runway
- **Holding short**: if you have to cross a runway, hold short and select the corresponding transmission from the menu ("ATC ACTIONS > HOLDING SHORT RWY NN"). The menu will contain an option for every runway in the airport.
- **Handoff to Tower**: when you get close to the designated holding point for departure, GND will issue an instruction to contact TWR. If not (GND was talking to another aircraft), transmit the "holding short..." as explained above, and you will be instructed to contact TWR.
- **Checking in with Tower**: in this version, do NOT check in with the Tower until you are the first in line holding short of the departure runway (otherwise, it will confuse the TWR and it will think you are the next for departure). 
- After checking in with the Tower, follow its instructions and clearances
- Have a nice flight :)

#### AI traffic

- **When the flight starts**, the AI aircraft should park at random gates at the airport. 
- **The default load factor** is 70%.
  - The load factor is the percent of "usable" airport gates assigned to AI traffic. The "usable" gates are those excluding GA/cargo ramps and helipads.     Out of selected usable gates, one half is for departures (the parking AI aircraft), the other half is reserved for arrivals.
  - AI traffic can be reloaded with a different load factor (50% and 100%) through the menu. Re-loading schedules will cause the ATC to "forget" your flight as well, and you'll have to start from IFR clearance again. 
- **AI traffic will depart and arrive** at fixed intervals of time (~3 minutes). This interval will increase/decrease according to the selected load factor.
- **AI traffic will chat with the ATC**: traffic and ATC will exchange all of the necessary transmissions on the corresponding frequencies. You can hear the transmissions when the radios are powered and COM1 is tuned to one of the ATC frequencies.
- **When taxiing**:
  - the AI aircraft will always give way to your aircraft. 
  - AI aircraft will attempt to resolve conflicts between them by themselves (GND doesn't help them yet); sometimes it will succeed.

#### ATC

- This version includes CLR/DEL, GND, and TWR controllers at the user's departure airport
- Radio transmissions should be heard when the radios are powered on, and COM1 is tuned to airport CLR/DEL, GND, or TWR frequency.
  - Radio static noise should be heard, and the voice should have a "radio" timbre
  - AI pilots and controllers will mimic unique voices, as much as possible
- **CLR/DEL**:
  - issues mockup clearances to AI flights
  - for the user's flight it picks the destination and the SID/transition from the flight plan
- **GND**:
  - finds the shortest taxi paths between the gates and the runways
  - attempts to separate arrival and departure taxi wherever parallel taxiways exist
  - clears to cross inactive runways
  - coordinates with TWR when clearing to cross the active runways
  - hands off departures to TWR when in close proximity to the departure holding point
- **TWR**:
  - selects the active runways as follows:
    - if parallel runways exist, it picks one runway for departures and up to 2 runways for arrivals
    - it picks the longest runways (if parallel runways exist, it picks the group with the greatest average length)
  - ensures runway separation:
    - issues takeoff and landing clearances
    - performs LUAW operations
    - issues Go Around requests
    - cooperates with GND for clearing taxiing aircraft to cross active runways
    - hands off arrivals to GND

## Limitations

- (To be defined)

