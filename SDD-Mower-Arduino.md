# Arduino

The different software components of the Arduino are as follows:

* [Driver](https://github.com/DanielCoder1337/Laderlappen/wiki/SDD-Mower-Arduino#driver)
* [SensorHandler](https://github.com/DanielCoder1337/Laderlappen/wiki/SDD-Mower-Arduino#sensorhandler)
* [Planner](https://github.com/DanielCoder1337/Laderlappen/wiki/SDD-Mower-Arduino#planner)
* [ProtocolHandler](https://github.com/DanielCoder1337/Laderlappen/wiki/SDD-Mower-Arduino#protocolhandler)
* [UsbCommunicator](https://github.com/DanielCoder1337/Laderlappen/wiki/SDD-Mower-Arduino#usbcommunicator)
* [Main](https://github.com/DanielCoder1337/Laderlappen/wiki/SDD-Mower-Arduino#main)

Descriptions of all Arduino software components are provided below.

TODO: Beskrivning av komponenternas generella struktur (loop, etc.)

## Driver

The Driver component handles controlling the motors of the robot. It can drive in a straight line, forwards or backwards, or rotate on the spot. It has a state machine structure with the states S_IDLE, S_DRIVING, S_DRIVING_DISTANCE, S_ROTATING, S_ROTATING_DEGREES, and S_STOPPING. The initial state is S_IDLE.

Below, the public part of the Driver class is presented.

```
enum MainState : int {S_IDLE, S_DRIVING, S_DRIVING_DISTANCE, S_ROTATING, S_ROTATING_DEGREES, S_STOPPING};
enum Direction : int {LEFT, RIGHT, FORWARD, REVERSE};

Driver();

void drive(float speed);
void drive(long distance, float speed);
void rotate(float speed);
void rotate(float degrees, float speed);
void stop();

int getState();
int getDirection();

long getPositionX();
long getPositionY();
float getRotation();
void resetPosition();

void loop();
```

### Driving straight

For driving in a straight line, it can either be set to drive a specified distance with a specified speed (S_DRIVING_DISTANCE), or set to just drive with a specified speed (S_DRIVING). When set to drive with a specified speed, the speed can be changed while the robot is still running. The robot can only set to drive if it is in the S_IDLE state.

When driving with distance and speed specified, a positive distance makes the robot drive forwards and a negative distance makes it drive backwards. The speed is positive. When driving with just the speed specified, a positive speed makes the robot drive forwards and a negative speed makes it drive backwards. The distance is specified in millimeters. The speed does not have a specific unit, but an appropriate range is between 0 and 200.

### Rotating

For rotating on the spot, the robot can either be set to rotate a specific angle with a specific speed (S_ROTATE_DEGREES), or just rotate with a specific speed (S_ROTATE). When set to rotate with a specified speed, the speed can be changed while the robot is still running. The robot can only set to rotate if it is in the S_IDLE state.

When rotating with angle and speed specified, a positive angle makes the robot turn left and a negative angle makes it turn right. The speed is positive. When rotating with just the speed specified, a positive speed makes the robot turn left and a negative speed makes it turn right. The angle is specified in degrees. The speed does not have a specific unit, but an appropriate range is between 0 and 200.

### Stopping

The robot can be stopped at any time, which changes its state to S_STOPPING.

### Positioning and general information

The Driver component provides an estimation of the robot's position and rotation on a 2D plane (cartesian coordination system with X and Y axes). The unit of position is millimeters and the unit of rotation is degrees (in the interval 0-360). When a Driver object is created, or when `void resetPosition()` is called, the robot's position in both the X and Y direction is set to 0 and the rotation is set to 0 degrees. A rotation of 0 degrees means the robot's front side is in the same direction as the positive X axis. The rotation increases counterclockwise. The estimation has low accuracy and will drift from the robots real position over time. 

Information about the robot's current direction of travel (last direction, if it is stopped) is provided by `int getDirection()`. The direction is represented by the Direction enumeration, with the possible values LEFT, RIGHT, FORWARD, and REVERSE.

## SensorHandler

The SensorHandler component handles the sensors of the robot. It provides sensor data from the robot's line follower sensor, used to sense the boundary, and from the ultrasonic sensor, used to sense the proximity to obstacles.

Below, the public part of the SensorHandler class is presented.

```
enum lineSensorState {LEFT_LINE_SENSOR_TRUE = S1_IN_S2_OUT, RIGHT_LINE_SENSOR_TRUE = S1_OUT_S2_IN, BOTH_LINE_SENSOR_TRUE = S1_IN_S2_IN, BOTH_LINE_SENSOR_FALSE = S1_OUT_S2_OUT}_lineSensorState;

SensorHandler(int ultrasonicPort = PORT_7, int lineFollowerPort = PORT_6);

int getProximity();
int getBoundary();

void loop();
```

### Proximity sensing

The SensorHandler provides information of the proximity to objects by the function `int getProximity()`. The unit of proximity is millimeters. The sensor can sense in an interval of 30-4000mm.

### Boundary sensing

The SensorHandler can sense if the robot is on the boundary line. Getting information of if the robot is on the boundary line is done through the function `int getBoundary()`. The function returns values from the lineSensorState enumeration. For example, LEFT_LINE_SENSOR_TRUE means that only the left line sensor is on the boundary line.

## Planner

The Planner component handles the autonomous driving of the robot and also provides the ability to manually steer the robot, with some supervision. Planner has a state machine structure with the states S_IDLE, S_AUTONOMOUS, and S_MANUAL. The initial state is S_IDLE.

Below, the public part of the Planner class is presented.

```
enum class MainState : int {S_IDLE, S_AUTONOMOUS, S_MANUAL};
enum class Event : int {NONE, CLOSE_PROXIMITY, OUTSIDE_BOUNDARY};

Planner(Driver* pDriver, SensorHandler* pSensorHandler);

void start();
void stop();

void manualDrive(float targetSpeed);
void manualRotate(float targetSpeed);
void manualStop();

int getState();

int getEvent();

void loop();
```

### Autonomous driving

When driving autonomously, the robot will try to stay within the boundary and avoid any obstacles. Autonomus driving can be started and stopped by the functions `start()` and `stop()`. Starting autonomous driving changes Planner's state to S_AUTONOMOUS. Stopping changes the state to S_IDLE. Autonomous driving can only be started if Planner is in the state S_IDLE.

### Manual driving

Manual driving can be started by calling the functions `manualDrive(float targetSpeed)`, which makes the robot drive in a straight line with a target speed, and `manualRotate(float targetSpeed)`, which makes the robot rotate with a target speed. Manual driving can be stopped by calling the function `manualStop()`. Starting manual driving changes Planner's state to S_MANUAL, while stopping manual driving changes the state to S_IDLE. Manual driving can only be started if Planner is in the state S_IDLE.

For `manualDrive(float targetSpeed)`, a positive speed makes the robot drive forwards and a negative speed makes the robot drive backwards. For `manualRotate(float targetSpeed)`, a positive speed makes the robot turn left and a negative speed makes the robot turn right. 

### Events

When the robot gets in too close proximity to an object or it drives onto the boundary line, events are triggered. The last event can be fetched from the function `int getEvent()`, which returns a value from the Event enumeration. When `int getEvent()` is called, Planner internally resets the event to NONE.

## ProtocolHandler

## UsbCommunicator

## Main