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
<ul>
  <li>all frame data Byte values (D1, D2, etc) expressed in 2-digit hexidecimal (00-FF), which is 8 bits.
  <li>CAN frame data is by definition "big endian".. more significant bytes are first.  However it's really up to the system designer whether to honor this.  It's not clear whether Super73 honored this or not yet.  Observations so far show S73 CAN data is "small endian" (LSB to left, MSB to right)
  <li>A frame with data length=0 is a "RemoTe Request" frame (RTR) and is requesting another node send that frame of that msgID but with a non-zero data length (i.e. some data)
</ul>

<table width="100%">
  <tr>
    <th>Model</th>
    <th>Source</th>
    <th>Msg ID</th>
    <th>Data Len</th>
    <th>Per (ms)</th>
    <th>Function</th>
    <th>D1</th>
    <th>D2</th>
    <th>D3</th>
    <th>D4</th>
    <th>D5</th>
    <th>D6</th>
    <th>D7</th>
    <th>D8</th>
    <td>ASCII</td>
    <td>Note</td>
  </tr>

  <tr>
    <td>R</td>
    <td>Ctrl</td>
    <td>200</td>
    <td>8</td>
    <td></td>
    <td>Range or ODO?</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td>R</td>
    <td>Ctrl</td>
    <td>201</td>
    <td>5</td>
    <td>100</td>
    <td>Speed, Brake, ...</td>
    <td>Speed LSB (00-FF)</td>
    <td>Speed MSB (00-04?)</td>
    <td></td>
    <td></td>
    <td>Brake (60/64)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>

<tr>
    <td>R</td>
    <td>Ctrl</td>
    <td>202</td>
    <td>8</td>
    <td>1000</td>
    <td>?</td>
    <td></td>
    <td>(alternates 3F/40 while driving)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
</tr>

<tr>
    <td>R</td>
    <td>Disp</td>
    <td>210</td>
    <td>0</td>
    <td>31835</td>
    <td>Remote Request for frame 210</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td></td>
    <td>When Bytes=0, Disp is requesting Ctrl send msgID 210</td>
</tr>

<tr>
    <td>R</td>
    <td>Ctrl</td>
    <td>210</td>
    <td>8</td>
    <td></td>
    <td>Bike model code and vers?</td>
    <td>53</td>
    <td>37</td>
    <td>33</td>
    <td>52</td>
    <td>58</td>
    <td>5F</td>
    <td>32</td>
    <td>30</td>
    <td>S73RX_20</td>
    <td>This was Ctrl response to remote request for msgID 210</td>
</tr>
<tr>
    <td>R</td>
    <td>Disp</td>
    <td>211</td>
    <td>0</td>
    <td>31836</td>
    <td>Remote Request for frame 211</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td></td>
    <td>When Bytes=0, Disp is requesting Ctrl send msgID 211</td>
</tr>

<tr>
    <td>R</td>
    <td>Ctrl</td>
    <td>211</td>
    <td>8</td>
    <td></td>
    <td>?</td>
    <td>30</td>
    <td>36</td>
    <td>30</td>
    <td>33</td>
    <td>30</td>
    <td>31</td>
    <td>30</td>
    <td>36</td>
    <td>06030106</td>
    <td>This was Ctrl response to remote request for msgID 211</td>
</tr>

<tr>
    <td>R</td>
    <td>Disp</td>
    <td>212</td>
    <td>0</td>
    <td>22121</td>
    <td>Remote Request for frame 212</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td>n/a</td>
    <td></td>
    <td>When Bytes=0, Disp is requesting Ctrl send msgID 212</td>
</tr>

<tr>
    <td>R</td>
    <td>Ctrl</td>
    <td>222</td>
    <td>8</td>
    <td>50</td>
    <td>Throttle</td>
    <td>Throttle at startup LSB</td>
    <td>Throttle at startup MSB</td>
    <td>Throttle current LSB</td>
    <td>Throttle current MSB</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
</tr>

<tr>
    <td>R</td>
    <td>Disp</td>
    <td>300</td>
    <td>8</td>
    <td>100</td>
    <td>Display stats</td>
    <td>Drive Mode (00,01,02,03)</td>
    <td></td>
    <td>Headlamp sw (00/01)</td>
    <td></td>
    <td>Pedal Assist Sensitivity (00,0F,19,2D,64)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
</tr>

<tr>
    <td>R</td>
    <td>Disp</td>
    <td>302</td>
    <td>8</td>
    <td>31834</td>
    <td></td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td></td>
    <td></td>
</tr>

<tr>
    <td>R</td>
    <td>Batt</td>
    <td>400</td>
    <td>8</td>
    <td>107</td>
    <td>Batt input/output status</td>
    <td></td>
    <td></td>
    <td>Bit flags<ul><li>".... 1..." = Output allow<li>".... .1.." = Charge enable<li>"1... ...." = Charging</ul></td>
    <td>Bit flags<ul><li>"1... ...." = Charging<li>"...1 ...." Output disallow</ul></td>
    <td>SOC?, odd scale (0x05=limping, 0x3A(58d)=full[54.0v]).  Frame 0x402-D1 has better scale</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>D3/D4 are bitwise ORs of bit flags.  E.g. Normal state: 08/00.  Charging: 8C/80 .  BMS block: 00/10 (removed @35s)</td>
</tr>

<tr>
    <td>R</td>
    <td>Batt</td>
    <td>401</td>
    <td>8</td>
    <td>106</td>
    <td>Batt V, Batt Chg A</td>
    <td>BV LSB</td>
    <td>BV MSB</td>
    <td></td>
    <td></td>
    <td>BchgA LSB</td>
    <td>BchgA MSB</td>
    <td></td>
    <td></td>
    <td></td>
    <td>Value = (LSBd + MSBd*256)/1000</td>
</tr>

<tr>
    <td>R</td>
    <td>Batt</td>
    <td>402</td>
    <td>8</td>
    <td>3183</td>
    <td>Battery State of Charge</td>
    <td>SOC% (Maxes at 0x64 = 100d)</td>
    <td></td>
    <td></td>
    <td></td>
    <td>BQ1 LSB</td>
    <td>BQ1 </td>
    <td>BQ1 MSB</td>
    <td></td>
    <td></td>
    <td>D5-7 might be coulomb counting</td>
</tr>

<tr>
    <td>R</td>
    <td>Batt</td>
    <td>403</td>
    <td>8</td>
    <td>3184</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>BQ2 LSB</td>
    <td>BQ2</td>
    <td>BQ2 MSB</td>
    <td></td>
    <td></td>
    <td>D5-7 might be coulomb counting.</td>
</tr>

<tr>
    <td>R</td>
    <td>Batt</td>
    <td>404</td>
    <td>8</td>
    <td>3183</td>
    <td>Batt temp</td>
    <td></td>
    <td></td>
    <td>Batt temp LSB</td>
    <td>Batt temp MSB</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Temp (C) = (LSBd+MSBd*256)/10</td>
</tr>


<tr>
    <td>R/S2</td>
    <td>Batt</td>
    <td>410</td>
    <td>8</td>
    <td>4249</td>
    <td>Batt SN 1/2</td>
    <td>53 ("S")</td>
    <td>37 ("7")</td>
    <td>33 ("3")</td>
    <td>2d ("-")</td>
    <td>(y1)</td>
    <td>(y2)</td>
    <td>(m1)</td>
    <td>(m2)</td>
    <td>S73-2209 (for example)</td>
    <td>Batt serial #, part 1 of 2.  Will match sticker on underside</td>
</tr>

<tr>
    <td>R/S2</td>
    <td>Batt</td>
    <td>411</td>
    <td>8</td>
    <td>30491</td>
    <td>Batt SN 2/2</td>
    <td>(d1)</td>
    <td>(d2)</td>
    <td>Seq1</td>
    <td>Seq2</td>
    <td>Seq3</td>
    <td>Seq4</td>
    <td>52 ("R")</td>
    <td>53 ("S")</td>
    <td>060256RS (for example)</td>
    <td>Batt serial #, part 2 of 2.  Will match sticker on underside.  "RS" is maybe the Newport platform R and S2 series.</td>
</tr>

<tr>
    <td>R</td>
    <td>Batt</td>
    <td>412</td>
    <td>8</td>
    <td>4247</td>
    <td>Error statuses (0=ok)?</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td></td>
    <td></td>
</tr>

<tr>
    <td>R</td>
    <td>Batt</td>
    <td>423</td>
    <td>8</td>
    <td>0</td>
    <td>Batt powering off</td>
    <td>88</td>
    <td>DD</td>
    <td>88</td>
    <td>DD</td>
    <td>88</td>
    <td>DD</td>
    <td>88</td>
    <td>DD</td>
    <td></td>
    <td>Sent when press power button to turn off, or if batt turns self off after charging or inactivity</td>
</tr>

<tr>
    <td>R,S2</td>
    <td>Batt 3&4</td>
    <td>466</td>
    <td>8</td>
    <td>2124</td>
    <td>FW vers?  Handshake?</td>
    <td>30</td>
    <td>32</td>
    <td>30</td>
    <td>35</td>
    <td>56</td>
    <td>35</td>
    <td>30</td>
    <td>31</td>
    <td>0205V501</td>
    <td></td>
</tr>

<tr>
    <td>R</td>
    <td>Batt 2</td>
    <td>466</td>
    <td>8</td>
    <td>2124</td>
    <td>unknown</td>
    <td>00</td>
    <td>FF</td>
    <td>00</td>
    <td>00</td>
    <td>00</td>
    <td>33</td>
    <td>30</td>
    <td>30</td>
    <td>.....300</td>
    <td></td>
</tr>

<tr>
    <td>R</td>
    <td>Ctrl</td>
    <td>64a</td>
    <td>8</td>
    <td>100</td>
    <td>..., brake, ...</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>Brake state (00/40)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
</tr>

</table>

<p>
Data elements yet to locate in the CAN traffic:
<ul>
<li>battery charge/discharge cycle counter
<li><strike>battery voltage</strike>, <strike>battery temperature</strike>
<li>motor current, motor temp
<li>distance traveled (for odo)
<li>pedal cadence, pedal crank torque
<li>S73 Battery handshake
<li>Battery BMS signals to the controller to reduce consumption when outside tolerances
<li>Any unique comms that happen when bike goes into limp mode near end of range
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
<li>Should include a "boss key" to quickly reset drive mode to mode 1 or 2 (for when stopped by "the fuzz" in a country where one can't legally operate on public roads in drive mode 3 or 4).  Maybe ideally just "subtract 2", so if in mode 4 it drops to 2 and if in mode 3 it drops to 1, this way it stays in PAS vs throttle mode user selected, but just limits the speed.  Note that given the behavior of the "drive mode persist" feature, simply powering the bike off and on (which is how riders solve the fuzz problem today) won't reset the drive mode anymore so we really owe it to them to give them an alternative way to reset the mode to lower level quickly.  Preferably a dedicated hardware button (or long press of a shared function button), or maybe something like a game cheat code like alternating the handbrakes left/right/left/right in quick succession, two power cycles in (sort of) quick succession, etc.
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



