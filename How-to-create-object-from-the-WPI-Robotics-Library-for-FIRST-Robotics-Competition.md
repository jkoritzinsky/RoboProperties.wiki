## The `WpiLibLoader` class
This class takes an `AbstractPropertyLoader` and uses it to load objects from WPILib.  For example, it can load speed controllers, relays, solenoids, compressors, and `RobotDrive` objects.  To load these objects, WpiLibLoader requires the configuration options to have nested properties, also called "fields".
### Nested properties (aka fields)
A nested property is just an extension of a path.  For example, to get the nested property "number" from the path "regional" "team", the resulting path would be "regional" "team" "number".

The following sections of this file explain what nested properties each object needs.
### `SpeedController` objects
- `type` field
 - __Required__
 - Describes what type of speed controller you want to load
 - Possible values:

||||
|-------|-------|-------|
|Victor|Talon|Jaguar|
|VictorSP | TalonSRX | |
| | CANTalon | CANJaguar|

- `port` field
 - __Required__
 - The PWM port number or CAN ID of the speed controller
### `Solenoid` objects
- `port` field
 - __Required__
 - The port on the Pneumatic Control Module the solenoid is attached to.
- `canID` field
 - *Optional*
 - The CAN ID of the Pneumatic Control Module the solenoid is attached to.
 - If this is not supplied, it will default to the WPILib default (as of 2015, it is 0).
### `Relay` objects
- `port` field
 - __Required__
 - The Relay port on the roboRIO the relay is connected to.
- `direction` field
 - *Optional*
 - The direction the Relay can be set.
 - Possible values are the values in the `edu.wpi.first.wpilibj.Relay.Direction` enumeration.
 - Will default to allowing both directions of the Relay to be set.
### `Servo` objects
- `port` field
 - __Required__
 - The PWM port on the roboRIO that the servo is connected to.
### `Compressor` objects
- `canID` field
 - *Optional*
 - The CAN ID of the Pneumatic Control Module the compressor is attached to.
 - If this is not supplied, it will default to the WPILib default (as of 2015, it is 0).
### `RobotDrive` objects
- `numWheels` field
 - __Required__
 - The number of wheels to create the `RobotDrive` instance with.
 - Is either `2` or `4`.
- If `numWheels` is 2
 - `leftWheel` field
 - __Required__
 - The left wheel of the `RobotDrive`.
 - Is a `SpeedController`, so it is loaded as a `SpeedController`
  - See: `SpeedControler` objects section earlier in this page.
 - `rightWheel` field
 - __Required__
 - The right wheel of the `RobotDrive`
 - Is a `SpeedController`, so it is loaded as a `SpeedController`
  - See: `SpeedControler` objects section earlier in this page.
- If `numWheels` is 4
 - `frontLeftWheel` field
 - __Required__
 - The front left wheel of the `RobotDrive`.
 - Is a `SpeedController`, so it is loaded as a `SpeedController`
  - See: `SpeedControler` objects section earlier in this page.
 - `rearLeftWheel` field
 - __Required__
 - The rear left wheel of the `RobotDrive`.
 - Is a `SpeedController`, so it is loaded as a `SpeedController`
  - See: `SpeedControler` objects section earlier in this page.
  - See: `SpeedControler` objects section earlier in this page.
 - `frontRightWheel` field
 - __Required__
 - The front right wheel of the `RobotDrive`
 - Is a `SpeedController`, so it is loaded as a `SpeedController`
  - See: `SpeedControler` objects section earlier in this page.
  - See: `SpeedControler` objects section earlier in this page.
 - `rearRightWheel` field
 - __Required__
 - The rear right wheel of the `RobotDrive`
 - Is a `SpeedController`, so it is loaded as a `SpeedController`
  - See: `SpeedControler` objects section earlier in this page.