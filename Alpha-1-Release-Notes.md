## What to expect

- Requirements: Windows 10 (7+ should be OK but not tested), X-Plane 11.50
- Start flight at a gate in a towered airport that has taxiways

#### AI traffic

- **When the flight starts**, the AI aircraft should park at random gates at the airport. 
- **The default load factor** is 70%.
  - AI traffic can be reloaded with a different load factor (50% and 100%) through the menu. Re-loading schedules will cause the ATC to "forget" your flight as well, and you'll have to start from IFR clearance again. 
  - The load factor is the percent of "usable" airport gates assigned to AI traffic. The "usable" gates are those excluding GA/cargo ramps and helipads. Out of selected usable gates, one half is for departures (the parking AI aircraft), the other half is reserved for arrivals.
- **AI traffic will depart and arrive** at fixed intervals of time (~3 minutes). This interval will increase/decrease according to the selected load factor.

#### ATC

- This version includes CLR/DEL, GND, and TWR controllers at the user's departure airport
- Radio transmissions should be heard when the radios are powered on, and COM1 is tuned to airport CLR/DEL, GND, or TWR frequency.
  - Radio static noise should be heard 

#### User's flight

- **Filing flight plan** from an .fms or .fmx file in X-Plane's `Outputs/FMS Plans` directory
  - If filing an .fmx flight plan (which is Zibo-specific format), and the plan specifies flight number in the format `ABCnnnnn` where `ABC` is an ICAO airline code (and `nnnnn` is anything else), the plugin will pick the correct airline callsign for the flight. For example, flight no. `QFA737` will get callsign `Quantas 737`.
  - If you've just saved a flight plan to a file, it won't appear in the menu - first choose the "Reload list" option, then go to the menu again.
- **Request IFR clearance**: will provide clearance according to your flight plan. The destination and the SID are from the flight plan. Weather, altimeter, initial climb, and further clearance is a mockup data.
- **Request push and start**: will always be approved. In the push instructions, the expected runway is real, the rest is a mockup.
- **Request taxi**: will provide real taxi instructions to the departure runway
- **Holding short**: if you have to cross another runway, hold short and select the corresponding item in the menu ("ATC ACTIONS > HOLDING SHORT RWY NN"). The menu will contain an option for every 

## Limitations


