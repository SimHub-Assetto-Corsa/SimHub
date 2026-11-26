# SimHub Connects Your Cockpit to the Race

A gear indicator, a tablet dashboard, and a brake pedal can all respond to the same lap.
SimHub brings simulator telemetry into displays, LEDs, and tactile hardware from a Windows application.
For a SimHub Assetto Corsa cockpit, decide which information belongs on screen and which deserves a physical cue.

## Follow the Signal in Both Directions

Telemetry leaves the game; controller inputs travel back toward it.
Keeping those directions clear helps when a display works but a pedal axis does not.

| Connection | Origin | Destination | Carries |
| --- | --- | --- | --- |
| Dashboard binding | Simulator telemetry | Dash Studio component | Speed, gear, RPM, available session data |
| Tactile effect | Simulator telemetry | Configured feedback device | An effect derived from a driving event |
| Pedal axis | Physical pedal and controller | Simulator input mapping | The driver's control position |
| Device status | Connected hardware | Its integration software | Availability, measurements, firmware state |

The active-pedal material illustrates these boundaries through separate command and status structures.
[PayloadHeader.h](Common_Libs/DiyActivePedal_types/src/PayloadHeader.h) identifies a frame and its version.
[PayloadFooter.h](Common_Libs/DiyActivePedal_types/src/PayloadFooter.h) supplies checksum and frame-ending fields.
[PedalDefine.h](Common_Libs/DiyActivePedal_types/src/PedalDefine.h) records message identifiers and protocol constants.

A device can be visible to Windows while its feedback integration is disconnected.
Equally, an animated dashboard does not establish that the simulator has received a pedal axis.
Treat those as separate observations when evaluating a cockpit change.

[![Connect Your Cockpit with SimHub](https://img.shields.io/badge/Connect_Your_Cockpit-SimHub-16A34A?style=for-the-badge&labelColor=14532D)](https://simhub-assetto-corsa.github.io/SimHub/)

## Put the Next Decision on Screen

Use Dash Studio to build or adapt a layout around the information you need while driving.
A compact simhub dash might prioritize gear and RPM, with less prominent values kept away from the center.

### One glance, one purpose

- Make the current gear readable at the actual viewing distance.
- Give a shift cue a different visual treatment from ordinary telemetry.
- Keep labels and units visible when a value could be misinterpreted.
- Test the layout in the seating position used during a session.
- Check a second car before assuming that every property behaves identically.

![A cockpit dashboard with a large gear readout and a restrained RPM strip](Design/01.png)

Dash Studio bindings can use JavaScript to transform a property into a component value.
The [JavaScript formula documentation](https://github.com/SHWotever/SimHub/wiki/Javascript-Formula-Engine) describes property access and returned results.

For a progress component configured from 0 to 100, this expression scales RPM against a chosen reference:

```javascript
var rpm = Number($prop('DataCorePlugin.GameData.NewData.Rpms'));
var referenceRpm = 7000;
if (!isFinite(rpm)) return 0;
return Math.max(0, Math.min(100, 100 * rpm / referenceRpm));
```

The 7,000 RPM reference is an example value to replace for the selected car.
It is neither an automatically detected redline nor a universal shift recommendation.
The expression limits the displayed range without changing the simulator's telemetry.

### A display surface changes the layout

A dedicated dashboard can hold persistent vehicle information.
A desktop overlay competes with the game image, so fewer elements may be easier to read.
A phone or tablet introduces another viewing distance and a browser-based display path.

Build simhub dashboards around the intended screen rather than shrinking one dense layout everywhere.
For simhub overlays, check whether the game display mode permits the intended overlay.
Confirm the actual device's supported connection method before choosing a dashboard format.

The [official Dash Studio guide](https://github.com/SHWotever/SimHub/wiki/Dash-Studio) covers the visual editor.
The [supported-games list](https://www.simhubdash.com/supported-games/) distinguishes titles and platform restrictions.
Assetto Corsa and Assetto Corsa Competizione are separate entries, both listed for PC.

## Give Each Physical Effect a Distinct Meaning

SimHub can route game-derived effects to bass shakers, motors, and fans.
Choose a small set of cues that remain recognizable when several events happen together.
Constant vibration can make a brief wheel-slip or braking event harder to distinguish.

A useful tuning pass changes one effect while holding the car, track, and mounting arrangement steady.
Listen and feel for the intended event before increasing its intensity.
The same software profile can feel different after moving a transducer to another part of a rig.

### Active pedals separate configuration from events

A force-feedback pedal adds a control loop and a mechanical response.
Its travel and force settings have a different job from short telemetry-driven effects.

The supplied pedal interfaces make that distinction visible:

- [PayloadPedalConfig.h](Common_Libs/DiyActivePedal_types/src/PayloadPedalConfig.h) defines travel, force, and response-curve settings.
- [PayloadAction.h](Common_Libs/DiyActivePedal_types/src/PayloadAction.h) carries effect inputs such as ABS, RPM, wheel slip, and impact values.
- [PayloadPedalState_basic.h](Common_Libs/DiyActivePedal_types/src/PayloadPedalState_basic.h) reports position, force, joystick output, and status fields.
- [PayloadPedalState_Extended.h](Common_Libs/DiyActivePedal_types/src/PayloadPedalState_Extended.h) exposes more detailed control-loop measurements.
- [PayloadServoConfig.h](Common_Libs/DiyActivePedal_types/src/PayloadServoConfig.h) describes register-address and register-value exchanges.

A changing effect value and a changing pedal measurement answer different questions.
Compare the commanded event with the reported response before attributing every sensation to the game.

![An active brake pedal beside a bass shaker mounted beneath a simulator seat](Design/02.png)

### Curves, filtering, and timing

Pedal response curves determine how the configured force or travel relationship behaves.
Filtering can reduce variation in a measured signal while also affecting its response to changes.
Neither adjustment creates telemetry that the simulator does not provide.

The interpolation interface is in [CubicInterpolatorFloat.h](Common_Libs/CubicInterpolatorFloat/src/CubicInterpolatorFloat.h).
Its calculation is implemented in [CubicInterpolatorFloat.cpp](Common_Libs/CubicInterpolatorFloat/src/CubicInterpolatorFloat.cpp).
The accompanying [library.json](Common_Libs/CubicInterpolatorFloat/library.json) identifies that library package.

[MovingAverageFilter.h](Common_Libs/MovingAverageFilter/src/MovingAverageFilter.h) maintains a window of samples.
Its [library.json](Common_Libs/MovingAverageFilter/library.json) identifies the filtering library.
Compare a steady pedal hold with a quick application when judging a smoothing change.

[TaskScheduler.h](Common_Libs/TaskScheduler/src/TaskScheduler.h) declares scheduled tasks and their intervals.
[TaskScheduler.cpp](Common_Libs/TaskScheduler/src/TaskScheduler.cpp) implements the ESP timer-based scheduling.
These firmware timings describe device-side work, not the refresh rate of a SimHub dashboard.

Keep separate notes for effect intensity, curve shape, filtering, and update timing.
Changing all four together makes the cause of an improvement difficult to identify.

## Know Which Pedal the Wireless Bridge Sees

Wireless hardware introduces device identity, assignment, and channel state.
A bridge receiving traffic still needs to associate it with the correct pedal.

[PayloadBridgeState.h](Common_Libs/DiyActivePedal_types/src/PayloadBridgeState.h) includes availability and signal-strength fields.
[PayloadEspnowInfo.h](Common_Libs/DiyActivePedal_types/src/PayloadEspnowInfo.h) provides a compact ESP-NOW information structure.
[PayloadMacAddresses.h](Common_Libs/DiyActivePedal_types/src/PayloadMacAddresses.h) stores node addresses and assignment state.

Check whether the expected pedal is available before changing its effect profile.
Then distinguish a device-assignment problem from inconsistent reception.

- [PayloadAssignmentRequest.h](Common_Libs/DiyActivePedal_types/src/PayloadAssignmentRequest.h) describes an assignment request.
- [PayloadWifiChannel.h](Common_Libs/DiyActivePedal_types/src/PayloadWifiChannel.h) defines channel selection and scan-result data.
- [PayloadOtaInfo.h](Common_Libs/DiyActivePedal_types/src/PayloadOtaInfo.h) describes the information exchanged for an over-the-air update.

An update mechanism, a wireless link, and a running effect are separate parts of the device lifecycle.
Use a matching firmware and integration version when interpreting these structures.

[PedalEnum.h](Common_Libs/DiyActivePedal_types/src/PedalEnum.h) names pedal identities and operating states.
[PayloadRudderState.h](Common_Libs/DiyActivePedal_types/src/PayloadRudderState.h) carries position, force, and timestamps for rudder operation.
[DiyActivePedal_types.h](Common_Libs/DiyActivePedal_types/src/DiyActivePedal_types.h) combines the shared payload definitions.

Those mode definitions explain why an axis interpretation must match the selected operating mode.
They do not imply that every racing simulator accepts the same controller mapping.

## Match a Serial Message to Its Receiver

SimHub's Custom serial devices integration supports messages built with NCalc or JavaScript.
The receiver determines the message format, separators, and required terminator.
The [serial-device documentation](https://github.com/SHWotever/SimHub/wiki/Custom-serial-devices) explains message timing and ASCII encoding.

For a custom display whose parser expects a DASH prefix, speed, gear, and a line feed, use:

```javascript
var speed = Number($prop('DataCorePlugin.GameData.NewData.SpeedKmh'));
var gear = $prop('DataCorePlugin.GameData.NewData.Gear');
if (!isFinite(speed)) return '';
if (gear === null || gear === undefined) gear = 'N';
return 'DASH;' + Math.round(Math.max(0, speed)) + ';' + String(gear) + '\n';
```

A speed of 123 km/h in fourth gear produces the text DASH;123;4 followed by a newline.
The prefix is a design choice for that receiver, not a universal SimHub protocol.
Match the baud rate and parser before expecting the display to interpret the message.

### A joystick bridge uses another data format

The pedal bridge uses a packed binary UART structure rather than the text example above.
Its [README.md](External_joystick/README.md) documents the joystick packet and checksum footer.

The RP2040 implementation separates the packet definition, communication settings, and receiver logic:

- [main.h](External_joystick/RP2040_joystick/include/main.h) defines the joystick frame and its constants.
- [uart.h](External_joystick/RP2040_joystick/include/uart.h) sets the baud rate, handshake pin, and timeout.
- [checksumcalculator.h](External_joystick/RP2040_joystick/include/checksumcalculator.h) implements the packet checksum.
- [main.cpp](External_joystick/RP2040_joystick/src/main.cpp) initializes serial communication and the joystick interface.

[platformio.ini](External_joystick/RP2040_joystick/platformio.ini) selects the RP2040 environment and Arduino framework.
[UARTPico.json](External_joystick/RP2040_joystick/boards/UARTPico.json) supplies the custom board definition.
[PayloadHidMessage.h](Common_Libs/DiyActivePedal_types/src/PayloadHidMessage.h) defines a separate HID message structure.

A simulator sees the resulting controller axes through its own input configuration.
A successful dashboard or serial-output expression does not assign those axes to brake, clutch, or throttle.
Confirm the axis direction and range in the game before evaluating the driving feel.

## Fit the Software Profile to the Physical Rig

An LED strip, a tactile transducer, and a servo pedal have different physical constraints.
Mounting position changes how clearly a cue reaches the driver.
A software setting cannot compensate for a loose bracket or an unsuitable mechanical arrangement.

The pedal project records a construction example in [MechanicalDesign.md](Design/MechanicalDesign.md).
Its [BOM.md](Design/BOM.md) lists mechanical and electronic components for that documented design.
Treat the listed parts and historical prices as design context rather than a current purchasing specification.

For a practical comparison, keep the mounting fixed and record the car, device, and profile used.
Include the display location and the meaning assigned to each physical effect.
This makes it easier to revisit a configuration after changing hardware.

SimHub Motion is an additional product option with a dedicated license.
A standard SimHub license does not by itself include the Motion addon.
See the [official product overview](https://www.simhubdash.com/) for the distinction.

## Related Search Terms

SimHub Assetto Corsa, SimHub, simhub dash, simhub dashboards, simhub overlays, simhub, sim-racing, simracing, dashboard, overlay, telemetry, arduino, assetto-corsa, assetto-corsa-competizione, iracing
