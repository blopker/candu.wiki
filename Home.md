Welcome to the CANdu wiki!

## Development progress

Development is just starting! Open up an issue on this repo if you'd like to help.

Currently, we are working to reverse engineer the CAN bus protocols on the bike. You'll need a CAN to USB device like this: https://openlightlabs.com/products/canable-pro-1-1-isolated-usb-to-can-adapter

## Prototype Setups

### Prototype 1 - Arduino / MCP2515

Hardware:
* Arduino Uno R3 ([Amazon](https://www.amazon.com/SunFounder-Board-Arduino-ATMEGA328P-ATMEGA16U2/dp/B08353DL5P))
* MCP2515 ([Amazon](https://www.amazon.com/dp/B07J9KZ4L4))

IDE:
* Arduino Web Editor ([link](https://create.arduino.cc/editor))
* Library: [arduino-mcp2515](https://github.com/blopker/candu/blob/main/arduino-mcp2515-master.zip)
* Library: [arduino-canhacker-master_modified](https://github.com/blopker/candu/blob/main/arduino-canhacker-master_modified.zip) (modified to add the library.properties file required by Arduino Web Editor)

Data Capture tool:
* Canhacker (local copy stored [here](https://github.com/blopker/candu/blob/main/Canhacker%20v2.00.01.zip).. it's older but predictable and works with the instructions)


## Protocol notes

Reserved for notes about the CAN protocol on the bike. This will be a table of devices on the bike with their known request and responses.

Sample Canhacker screen below.  Observing this type of display for changes while operating various features of the bike is how we located the data being changed and thus identified the meaning of many of the data bytes.

![Canhacker screen](https://github.com/blopker/candu/blob/main/230808%20trace%20001.png)

### Super73 CAN Traffic Analysis

<table>
<tr><td>
(Traffic Analysis Table is now an Excel file, uploaded to GitHub <a href="https://github.com/blopker/candu/blob/main/S73%20CAN%20Traffic%20Analysis.xlsx">here</a>)
</td></tr>
</table>

<ul>
  <li>all frame data Byte values (B1, B2, etc) expressed in 2-digit hexidecimal (00-FF), which is 8 bits.
  <li>CAN frame data is by definition "big endian".. more significant bytes are first, least significant are last.  However it's really up to the system designer whether to follow this convention.  Observations so far show S73 CAN data is "small endian" (LSB to left, MSB to right)
  <li>A frame with data length=0 is a "RemoTe Request" frame (RTR) and is requesting another node send that frame of that msgID but with a non-zero data length (i.e. some data)
</ul>

<p>
Data elements yet to locate in the CAN traffic:
<ul>
<li>battery charge/discharge cycle counter (charging state is known, counter not yet identified)
<li><strike>battery voltage</strike>, <strike>battery temperature</strike>
<li><strike>motor current, motor temp</strike>
<li><strike>distance traveled (for odo)</strike>
<li><strike>pedal cadence</strike>, pedal crank torque
<li>S73 Battery handshake (likely frames 410+411, maybe 466)
<li>Battery BMS signals to the controller to reduce consumption when outside tolerances (likely the already identified voltage and current parameters)
<li>Any unique comms that happen when bike goes into limp mode near end of range (working on it...)
<li><strike>Does the motor participate in CAN traffic?</strike>(no.. insufficient wires).  User reports of light jolts to rear tire causing temporary power dropouts..
<li> ...
</ul>

## Hardware notes

What hardware should we use? Some options: Arduino with a CAN shield, or a ESP32 using TWAI if feasible.





## Software notes

Programming will likely be in C, or MicroPython if we can get it working.

## Backlog / Feature Wishlist

### Drive Mode / PAS / Lighting Mode Persist

Basically emulate SuperDuper behavior in hardware - remember and automatically re-assert rider's preferred Drive Mode, PAS level and Lighting state after a bike power cycle.  Allow simple set, and option for lock.

Considerations:
<ul>
<li>how would the hardware store the user's preference (in flash mem, mem card, etc) and if flash mem, there are typically a limited number of overwrites (in the thousands, but potentially reachable) before that flash mem is "worn out".
<li>Should include a "boss key" to quickly reset drive mode to mode 1 or 2 (for when stopped by "the fuzz" in a country where one can't legally operate on public roads in drive mode 3 or 4).  Maybe ideally just "subtract 2", so if in mode 4 it drops to 2 and if in mode 3 it drops to 1, this way it stays in PAS vs throttle mode user selected, but just limits the speed.  Note that given the behavior of the "drive mode persist" feature, simply powering the bike off and on (which is how riders solve the fuzz problem today) won't reset the drive mode anymore once this solution is in place, so we really owe it to them to give them an alternative way to reset the mode to lower level quickly.  Preferably a dedicated hardware button (or long press of a shared function button), or maybe something like a game cheat code like alternating the handbrakes left/right/left/right in quick succession, two power cycles in (sort of) quick succession, etc.
<li>In fact, now that I think of it, using handbrake combos (or handbrake and throttle, but I like handbrake-only better) as ways to select options is a nice safety feature vs poking at either the diamond display or the Candu display or buttons while riding.. using brakes lightly but enough to trigger the brake signal in a pattern that Candu can watch for would help keep hands on handgrips and not be distracted while riding.  Can combine this with some sort of feeback to confirm the right command was received, either on a Candu display element (LED, screen, etc) or with some existing bike feature we can drive over CAN, like lighting flash if bike has factory lighting)
</ul>

### Lighting Control

Strobes - Turn continuous headlamp into a flashing headlamp for greater visibility.  Allow user to set flash frequency, duty cycle, different patterns, etc.  Variant: have an S.O.S. mode for emergency use.

Auto Headlamp - automatically turn on headlamp based on time of day (e.g. dusk) or photosensor in proxy box.  (Note - should probably avoid any autoshutOFF for safety reasons)

### Battery Control

Stock Battery Spoofing - Emulate the stock S73 battery handshake when stock battery not present, enabling rider to replace stock battery with aftermarket battery that does not send the S73 handshake and yet S73 controller still happy and lets bike operate.

Battery life extenders - Option to stop charging session when battery reaches 80% SOC (send shutdown frame): warning / notification when battery temp is low/high enough that it's shortening battery life; warning / notification when battery depleted and haven't recharged it in 24 hrs; etc.

Battery stats - display things like voltage, SOC, SOH, batt temperature, range (our own improved estimate), batt serial no, batt total runtime hours / charge cycles (if avail, otherwise estimated.. note can store this specific to batt serial #)

Point of no return - configurable SOC to show point of no return warning (e.g. 60%)

### App

App based config - Given the number of Candu / proxy box configurable features possible, have an app (SuperDuper?) that manages the user preferences and updated them in the proxy box.

App as display - rather than (or in addition to) an expensive hardware display, let the remote app serve as live display (user puts phone in bike mount).

SuperDuper cross marketing - once Candu is available, update SuperDuper to show user a  notification that Candu exists (one time, or periodic / don't show again option).

### Display stats (if display implemented)

## Odometer

The stock Super73 diamond display is notorious for randomly resetting it's odometer (typ. between 1500 and 2500 mi).  We could keep our own odometer without the annoying resets.

Would need to allow user to set the value for when first put on bike.

Could also implement trip odometers.



### Flight Data Recorder, for analysis or diagnostics

Should be optional (opt-in, for privacy reasons).  Store ride log data (either raw CAN frames, or some derived set of signals) to internal mem card, upload to phone app after ride.  Optionally allow rider to review and maybe even annotate if planning to send for support (this would require some coding effort), then allow rider to submit ride log to Candu support for help or because Candu devs asked for data for our own analysis/product improvement purposes.

### Parental Speed Governor

Allow parent to set max bike speed lower than factory max.  Not sure what amount of control we have over this purely at CAN traffic level (e.g. throttle spoofing).  Easy but limited solution is force Drive Mode no higher than 2 (limits to 20 Mph), but relies on child not knowing how to defeat the proxy box (e.g. simply disconnect it).  Note: if throttle is depressed partway at time of bike startup this has the effect of limiting the speed to an arbitrary value (due to controller auto throttle calibration routine); maybe we can leverage this for purposes of effectively setting a max speed...

### Bike keep-awake

When enabled, prevents bike battery from auto shutoff due to inactivity.  Optionally have a time limit on this that allows auto shutoff after a user specified period, effectively extending the stock auto shutoff threshhold.

### Improved Display
* "Fuel" Economy Display
* More accurate miles/time remaining on battery before limp mode (based on usage profile)

### Cruise control / adaptive cruise

### Remote Firmware Update capability / Remote diagnostics

### Security Lo-Jack Capability (theft deterrent, locator)

* Disable bike when a known phone is not present (bluetooth).  (Note, would probably need a manual override code for situations where user's phone battery dies or user forgot / lost phone, preferably customizable so isn't same override code for all users.  Also maybe allow a 2nd backup phone in case first phone not present, etc.  Also maybe NFC on keychain?)
* Connect to open wifis and report IP and wifi SSID.
* Add GPS module to get more accurate location info.
* Add SIM + GPRS module for full time connectivity.
* Embed Apple Tag.
* Hide device in the battery case to make it harder to access.
* Consider inserting module between controller and rest of bike rather than between display and rest of bike.  This would enable immobilizing bike by interrupting battery handshake when valid owner phone/key/fob not present.

### Wheelie Controls

Anti-wheelie option - user selectable; retard power when angle sensor detects bike is doing an unintentional wheelie.  This is of course predicated on the ability to actually control motor power from outside the controller, e.g. if we can spoof (or intercept, either in data or physically) the throttle input.  Not sure if bike includes an angle sensor so we'd likely have to add this to our hardware.  Other challenge is knowing the difference between a wheelie and just 2-wheel driving on an inclined surface.  Possible solution is to trigger the retardation based upon rate of increase of bike angle, not strictly the angle itself.

Wheelie-assist - use angle sensor (see note above about having to add one) to automatically vary the power supplied to the motor to maintain bike in a wheelie balance, like a Segway.  To accelerate/decelerate, user would lean forward/back.  Nutty idea but maybe.


## Diagnostics

<Ul>
<Li>Bike won't go
  <Ul>
  <Li>Battery on bike, power on
  <Li>power button illuminates?
    <Ul>
    <Li>If not... (Tbd)
    </Ul>
  <Li>Battery is Super73 brand? (Except S1 which allows aftermarket batt)
  <Li>Diamond display comes on?
    <Ul>
    <Li>if not.. is battery fully seated in battery bracket?  Nose of battery and bracket should be flush.
    <Li>battery may be in sleep/safe mode.  To reset battery: remove battery from bike, turn battery on and leave on for a 60 seconds, put battery back on bike and try again.
    </Ul>
  <Li>Display SOC ring shows > 25%?
    <Ul>
    <Li>If below 25%, bike likely in limp mode. You can limp home by pressing throttle all the way down and releasing repeatedly.
    </Ul>
  <Li>Throttle was not depressed at time of power on? (If so, will limit throttle range.  Turn battery off and on again and make sure throttle is not depressed at startup)
  <Li>Brake lever not depressed?  (Try disconnecting brake lever sensors)
  <Li>All wiring connections solid?
  </Ul>
<Li>Bike goes but won't reach full speed (20 mph in modes 1 & 2, 28-30 mph in modes 3 & 4)
  <Ul>
  <Li>Battery SOH needs to be above 25%, otherwise in limp mode
  <Li>Drive Mode needs to be either 3 or 4 to reach 28-30 mph (see Super73 app)
  <Li>If recent firmware, note that Drive Mode now resets to 2 at power-on.  Back to the app to set it higher.  Note 3rd party app SuperDuper helps keep Drive Mode at your preferred setting despite bike's Drive Mode reset behavior.
  </Ul>
<Li>Brakes squeal
  <Ul>
  <Li>tbd
  </Ul>
</Ul>



