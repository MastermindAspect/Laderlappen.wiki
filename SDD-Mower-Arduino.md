# Arduino

Descriptions of all Arduino software components are provided below.

TODO: Beskrivning av komponenternas generella struktur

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

For driving in a straight line, it can either be set to drive a specified distance with a specified speed (S_DRIVING_DISTANCE), or set to just drive with a specified speed (S_DRIVING). When set to drive with a specified speed, the speed can be changed while the robot is still running. When driving with distance and speed specified, a positive distance makes the robot drive forwards and a negative distance makes it drive backwards. The speed is positive. When driving with just the speed specified, a positive speed makes the robot drive forwards and a negative speed makes it drive backwards.

### Rotating

For rotating on the spot, the robot can either be set to rotate a specific angle with a specific speed (S_ROTATE_DEGREES), or just rotate with a specific speed (S_ROTATE). When set to rotate with a specified speed. When set to rotate with a specified speed, the speed can be changed while the robot is still running. When rotating with angle and speed specified, a positive angle makes the robot turn left and a negative angle makes it turn right. The speed is positive. When rotating with just the speed specified, a positive speed makes the robot turn left and a negative speed makes it turn right.

### Stopping

The robot can be stopped at any time.

## SensorHandler

## Planner

## ProtocolHandler

## UsbCommunicator

## Main