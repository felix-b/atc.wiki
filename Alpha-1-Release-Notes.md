## In this release

The Alpha 1 release partially covers the basics of IFR/airline operations at the user's departure airport (from cold & dark to takeoff).

This release features:
- AI pilots/controllers chatter
- AI aircraft departing and landing
- finding shortest taxi paths by Ground controller
- proper runway separation performed by Tower (a.k.a. local controller).
- user interaction with ATC from cold & dark to takeoff

## Getting Started

### Requirements

- Windows 10 (7+ should be OK but not tested)
- Windows Speech settings: at least one male and one female English voices installed
- X-Plane 11.50

#### MacOS and Linux

- MacOS users: the MacOS build is broken in this release, we'll fix it for the next one.
- Linux users: the plugin is designed to work on Linux, but that was never tested, and limitations are probable. We'll get to Linux at a later moment. 

### Installation

AT&C plugin is available for download as a zip archive:

- **Current official release (Alpha 1) is available on the download page at X-Plane.org (TODO: provide a link)**.
- In addition, the latest fixes and enhancements (not thoroughly tested!) are available as the "bleeding edge" builds - [here is how to get the latest one](https://github.com/felix-b/atc#getting-started).

Once you downloaded the .zip file, follow these instructions:

1. Make sure X-Plane is not running
1. Unpack the .zip archive so that the **airTrafficAndControl** folder from the archive goes under the X-Plane **plugins** folder. Your resulting directory structure should be like this:
   ```
   X-Plane 11
     |
     +-- Resources
           |
           +-- plugins
                 |
                 +-- airTrafficAndControl
                       |
                       +-- 64
                       +-- Resources
                       +-- speech
                       +-- sounds
   ```
1. Start X-Plane

## How to Use

1. **Start flight** at a gate in a towered airport with CLR/DEL, GND, and TWR frequencies, and WED taxiways
   - Starting cold & dark is recommended for the complete experience 
   - If it doesn't work at your favorite airport, try one of these: KJFK, YBBN, KMIA, KORD, KSEA

1. **File flight plan**
   - Go to Menu > Plugins > Air Traffic & Control > ATC Actions > File Flight Plan
   - The drop-down menu will show files in the `X-Plane 11/Output/FMS Plans` folder
   - If you don't have your flight plan file yet, you can enter it in GPS/FMC of your aircraft, then save
   - A newly saved file won't show in the flight plans dropdown automatically. For that, choose the "**(Refresh list)**" option first, then open the dropdown again.
   - If you fly Zibo, you can use the "Flight No" field in the FMC to let AT&C identify your airline. For that, enter a flight number in the format `NNN***` where `NNN` is 3-letter ICAO code of the desired airline and `***` is anything else. For example, flight no. `QFA1234` will get call sign `Qantas 1234`. Make sure that .fmx format is configured, and save the flight plan, then file it as explained above. 
   - The plugin will display a message box with your callsign for the flight. If the airline cannot be detected, the default callsign will be "United 737". This limitation will be removed in next releases - it will be possible to enter these values in a form.

1. **Request IFR clearance**

   - Make sure your aircraft avionics/radios are powered up
   - Tune COM1 to Clearance Delivery frequency at your airport. You can also do that from the plugin menu: Menu > Plugins > Air Traffic & Control > COM1 *ICAO* CLR/DEL, where *ICAO* is your airport code.
   - Wait at least 10 seconds to make sure no conversation is going on the frequency. In this version, when you tune to a frequency, you won't hear the transmission that's in the middle at that moment - you'll hear starting from with the next transmission.
   - Transmit your request through the menu: Menu > Plugins > Air Traffic & Control > ATC Actions > To CLR/DEL: Request IFR clearance.
   - The conversation will be handled for you

1. **Request push and start**

   - When ready to push, tune COM1 to Ground frequency at your airport, or Menu > Plugins > Air Traffic & Control > COM1 *ICAO* GND
   - Wait for your turn to talk, then transmit your request: Menu > Plugins > Air Traffic & Control > ATC Actions > To GND: Request push and start.
   - The conversation will be handled for you
   - Note that push instructions are a mockup in this version
   - Perform push as you normally do (for example, using BetterPushback or the default ground handling window)

1. **Request taxi**

   - When ready to taxi, make sure COM1 is tuned to Ground
   - It can be helpful to have the airport chart in front of you (for example, using AviTab plugin), before you listen to your taxi route 
   - Wait for your turn to talk, then transmit your request: Menu > Plugins > Air Traffic & Control > ATC Actions > To GND: Request taxi.
   - The conversation will be handled for you
   - You will be given a real taxi route, although the instructions may have some quirks in this version
   - Stay on the Ground frequency while taxiing

1. **Cross a runway (if your taxi route includes that)**

   - Stop at the hold short bars and make sure you're on the Ground frequency
   - Wait for your turn to talk, then transmit your report: Menu > Plugins > Air Traffic & Control > ATC Actions > To GND: Holding short RWY *NNN*. The dropdown menu will have an option for every runway in the airport - pick the correct one.
   - The conversation will be handled for you.
   - If you were instructed to hold position, you'll be cleared to cross at a later moment - stay on the Ground frequency and wait for the clearance (the conversation will be handled for you).

1. **Handoff to Tower**

   - When you're in close proximity to the departure holding point, the Ground will instruct you to contact Tower
   - If that didn't happen (the holding point is far from the threshold, or Ground was talking to another aircraft): report you're holding short of the departure runway, as explained above. In response, the Ground will instruct you to contact Tower.
   - Tune COM1 to Tower frequency, or use Menu > Plugins > Air Traffic & Control > COM1 *ICAO* TWR
   - Do NOT check in with the Tower yet! Not before you're the first in line for departure. (In this version, when you check in with the Tower, it thinks you are the next for departure). 

1. **Check In with Tower**
   - Once you're the first in line, wait for your turn to talk, then transmit your request: Menu > Plugins > Air Traffic & Control > ATC Actions > To TWR: Check in with tower.
   - The conversation will be handled for you
   - From this point on, stay on the Tower frequency, and comply with TWR controller's requests.

1. **The most important - enjoy your flight :)**

### How to tune the speed of speech

On Windows, the actual speed of the speech depends on a global setting. If the speech rate is too slow or too fast, it can be adjusted through Control Panel > search for "Speech" > Text-to-Speech Settings.

## How to Give Feedback

### If you found a bug

- **Please first look through the [Limitations section](#limitations)**, it can be that the problem is a known issue for this release
- **Send bug reports through the [X-Plane.org forum](https://forums.x-plane.org/) in PM to [felix-b](https://forums.x-plane.org/index.php?/profile/935501-felix-b/) or [togfox](https://forums.x-plane.org/index.php?/profile/192883-togfox/). To make the report helpful, please include all of the following:**
  - The Log.txt file from the X-Plane folder. *Note that this file is overwritten every time you launch X-Plane*
  - Steps to reproduce: what you've been doing when you encountered the bug
  - Expected behavior: what the plugin was expected to do
  - Actual behavior: what happened instead

### Any feedback is appreciated!

Talk to us in the **[AT&C thread at X-Plane.org forum](https://forums.x-plane.org/index.php?/forums/topic/224703-air-traffic-control-plugin-aka-developing-a-comprehensive-atc/)**.

## What should work

### User's flight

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

### AI traffic

- **When the flight starts**, the AI aircraft should park at random gates at the airport. 
- **The default load factor** is 70%.
  - The load factor is the percent of "usable" airport gates assigned to AI traffic. The "usable" gates are those excluding GA/cargo ramps and helipads.     Out of selected usable gates, one half is for departures (the parking AI aircraft), the other half is reserved for arrivals.
  - AI traffic can be reloaded with a different load factor (50% and 100%) through the menu. Re-loading schedules will cause the ATC to "forget" your flight as well, and you'll have to start from IFR clearance again. 
- **AI traffic will depart and arrive** at fixed intervals of time (~3 minutes). This interval will increase/decrease according to the selected load factor.
- **AI traffic will chat with the ATC**: traffic and ATC will exchange all of the necessary transmissions on the corresponding frequencies. You can hear the transmissions when the radios are powered and COM1 is tuned to one of the ATC frequencies.
- **When taxiing**:
  - the AI aircraft will always give way to your aircraft. 
  - AI aircraft will attempt to resolve conflicts between them by themselves (GND doesn't help them yet); sometimes it will succeed.

### ATC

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
  - selects the active runways by simplistic/demo logic:
    - if parallel runways exist, it picks one runway for departures and up to 2 runways for arrivals
    - it picks the longest runways (if parallel runways exist, it picks the group with the greatest average length)
  - ensures runway separation:
    - issues takeoff and landing clearances
    - performs LUAW operations
    - issues Go Around requests
    - cooperates with GND for clearing taxiing aircraft to cross active runways
    - hands off arrivals to GND

## Limitations

These are known limitations of the Alpha 1 release. All of them are in our roadmap.

#### Operations

- No VFR or GA operations
- Limited to user's departure airport (no en-route traffic/ATC; no traffic/ATC at destination airport)
- User must start a flight at a gate at an airport, or the ATC won't pick it (starting at a runway or an approach is not supported)
- Non-towered airports are not supported
- Airports that don't have all three of CLR/DEL, GND, and TWR frequencies are not supported
- Custom scenery for airports is ignored (only the default apt.dat is loaded)
- No weather
- No ATIS

#### User flight

- No way to file a flight plan manually
- No user interface for browsing communications transcript and selecting responses
- If the user's pilot workflow is confused by an unexpected sequence of actions, there is no way back
- Communication over COM2 is not supported

#### Speech 

- No speech recognition for the user to interact with ATC through voice
- AI speech: the plugin simulates unique voices based on only one male and one female voice, even when more voices are installed on the machine
- AI speech: when tuning COM1 to a different frequency, the current transmission on the new frequency is not heard; whereas current transmission on the old frequency continues to sound.
- AI speech: no way of adjusting the volume

#### ATC

- CLR/DEL controller provides mockup clearances to AI aircraft
- GND controller provides mockup push instructions
- GND controller doesn't include "hold short" in taxi instructions
- GND controller provides no conflict resolution for taxiing aircraft
- GND controller's taxi instructions sometimes include words spelled with phonetic alphabet (e.g. "ramp" -> Romeo Alpha Mike Papa).
- TWR controller doesn't take wake turbulence into account
- TWR controller select active runways according to simplistic length criteria and not according to the WED rules for the airport (winds, noise abutment procedures, and airport flows aren't taken into account).
- TWR controller assigns round-robin initial headings to departing aircraft, regardless of their departure procedures
- Multiple frequencies per controller position are not supported (e.g. "GND 118.3 north to 09/27, 121.5 south to 09/27")
- Phraseology is incorrect at some phrases (e.g. pilot says "Roger" when handed off to another controller, without reading the new frequency back)
- AI speech is not randomized, and thus sounds robotic (same phrases repeated over)

#### AI Traffic

- AI traffic is limited to Boeing 737-800
- Only few airlines are present
- AI pilots don't support the go-around request
- Arriving AI aircraft that received no landing clearance will still land, then excurse the runway and go away from the airport
- Taxi is unrealistic; sometimes AI planes go crazy during taxi turns
- Sometimes two taxiing AI aircraft get too close to each other
- When arriving and departing AI aircraft meet head-on on a taxiway, the arriving aircraft will taxi through the departing aircraft.
- No real airline schedules
- The demo schedules have fixed intervals and stop after a while (when all the inbound aircraft are landed and parked) - no turnaround happens.

#### Plugin/general

- The plugin doesn't load on MacOS and wasn't tested on Linux (although MacOS and Linux versions are included in the download)
- The plugin writes too many logs - there should be a way to turn logging off or keep to a minimum

We will continue maintaining and extending this list with the newly discovered issues.