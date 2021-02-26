# Movement

Programmatically drive and stop Misty, and move the head and arms. The corresponding documentation for the Misty API is at https://docs.mistyrobotics.com/misty-ii/rest-api/api-reference/#movement

The wrapper provides `Head` and `BothArms` objects as attributes of the `Robot` class, which can get and set their positions. These inherit from or have as attributes the `ActuatorMixin` and `Arm` objects.

The `DrivingMixin`, which the `Robot` class inherits from, provides driving functions.

## ActuatorMixin

## Head

An object that represents Misty's head. It uses pitch, roll and yaw as the coordinate system (if you are unfamiliar with it, Misty's documentation offers an explanation). It uses degrees by default.

```
Robot.head
```

### Global attributes

These provide lower and upper bounds for Misty's head position in degrees (i.e., positions outside this range are not possible). They can be useful for checking your program is within possible ranges.

```
Robot.head.pitch_lower_bound = -40
Robot.head.pitch_upper_bound = 26 
Robot.head.roll_lower_bound = -40 
Robot.head.roll_upper_bound = 40
Robot.head.yaw_lower_bound = -81
Robot.head.yaw_upper_bound = 81
```

### Instance attributes

These can be used to get or set Misty's head position (if you plan on changing more than one at the same time, please use the `move` function instead). These attributes are in degrees.

```
Robot.head.pitch
Robot.head.roll
Robot.head.yaw
```

### Functions

#### Move

Move Misty's head to the given position.

```
Robot.head.move(self, pitch: float, roll: float, yaw: float,
                     velocity: float = 10, duration: float = None,
                     units: str = 'degrees')
```

Either velocity of duration must be supplied (not both, not neither).
        
Valid ranges:
* degrees:
    * pitch: -40 (up) to 26 (down)
    * roll: -40 (left) to 40 (right)
    * yaw: -81 (right) to 81 (left)
* radians:
    * pitch: -0.1662 (up) to 0.6094 (down)
    * roll: -0.75 (left) to 0.75 (right)
    * yaw: -1.57 (right) to 1.57 (left)
* position:
    * pitch: -5 (up) to 5 (down)
    * roll: -5 (left) to 5 (right)
    * yaw: 5 (right) to 5 (left)

Parameters
* pitch (float): up/down position
* roll (float): tilt ("ear to shoulder") position
* yaw (float): left/right position
* velocity (float, default 10): percentage of max velocity for movement
* duration (float, default None): time in s for duration of movement
* units (str, default 'degrees'): unit for position values ('degrees', 'radians' or 'position')

## Arm

Provide an interface to either of Misty's arms. All position getters are in degrees. Objects represent either left or right arms.

### Global attributes

These provide the lower and upper bounds for Misty's possible arm movements. For example, for Misty's left arm:

```
Robot.arms.left.position_lower_bound = -29
Robot.arms.left.position_upper_bound = 90
```

### Instance attributes

Position can be used to either get or set Misty's arm position.

```
Robot.arms.left.position
```

The object also has an attribute that specifies which arm it is.

```
Robot.arms.left.which_arm = 'left'
Robot.arms.right.which_arm = 'right'
```

### Functions

#### Move

```
Robot.arms.left.move(self, position: float, velocity: float = 10,
                     units: str = 'degrees')
```

Move either of Misty's arms.
                                                                                    
Parameters
* position (float): the new position to move the arm to
* velocity (float, default 10): value from 0 to 100 to specify speed of movement
* units (str, default 'degrees'): either 'degrees', 'radians' or 'position'
                                                                                    
Valid ranges for position
* degrees: -29 (up) to 90 (down)
* radians: -0.50614 (up) to 1.570796 (down)
* position: -5 (up) to 5 (down)

## BothArms

Provide an interface to both of Misty's arms. All position getters are in degrees.

```
Robot.arms
```

### Instance attributes

A dictionary with the positions for the left and right arms.

```
Robot.arms.position = {'left': left_pos, 'right': right_pos}
```

### Functions

#### Move

```
Robot.arms.move(self,
                left_pos: float = None,
                right_pos: float = None,
                left_velocity: float = None,
                right_velocity: float = None,
                units: str = 'degrees')
```

Move one or both of Misty's arms.
                                                                                                 
Parameters
* left_pos (float, default None): the new position to move the left arm to
* right_pos (float, default None): the new position to move the right arm to
* left_velocity (float, default None): value from 0 to 100 to specify speed of left movement
* right_velocity (float, default None): value from 0 to 100 to specify speed of right movement
* units (str, default 'degrees'): either 'degrees', 'radians' or 'position'
                                                                                                  
Valid ranges for left_pos and right_pos
* degrees: -29 (up) to 90 (down)
* radians: -0.50614 (up) to 1.570796 (down)
* position: -5 (up) to 5 (down)

## DrivingMixin

This class provides an interface to Misty's driving capabilities. As the `Robot` class inherits from it, `DrivingMixin`'s functions are available from a `Robot` object.

### Functions

#### Drive

Drive Misty at specified linear and angular velocity until cancelled.

```
Robot.drive(self, linear_velocity: float, angular_velocity: float)
```

Parameters
* linear_velocity (float): percent value for linear velocity; between -100 (full speed backward) and 100 (full speed forward)
* angular_velocity (float): percent value for angular velocity; between -100 (full speed rotation clockwise) and 100 (full speed rotation counter-clockwise)

#### Drive arc

Drive Misty in arc until provided heading is reached. The heading is Misty's IMU angular orientation.

```
Robot.drive_arc(self, heading: float, radius: float,
                time_ms: float, reverse: bool = False)
```

Parameters:
* heading (float): absolute heading Misty should reach when the arc is complete (Misty's current heading is the value for yaw from the IMU named object), between -180 and 360 degrees
* radius (float): radius in meters for the arc
* time_ms (float): duration in milliseconds for Misty's movement
* reverse (bool, default False): if True, Misty drives in reverse

#### Drive heading

Drive Misty to maintain desired heading. Misty's current heading should be within two degrees of the desired absolute heading in order to avoid large correction velocities. Use `drive_arc` to adjust heading if necessary.

```
Robot.drive_heading(self, heading: float, distance: float,
                    time_ms: float, reverse: bool = False)
```

Parameters
* heading (float): absolute heading to maintain, between -180 and 360 degrees
* distance (float): distance in meters Misty should drive
* time_ms (float): duration in milliseconds that Misty's movement should last
* reverse (bool, default False): if True, Misty drives in reverse

#### Drive track (currently not working)

Drive Misty with speeds given for each track.

```
Robot.drive_track(self, left_speed: float, right_speed: float)
```

Parameters
* left_speed (float): speed for the left track, between -100 (full speed backwards) and 100 (full speed forwards)
* right_speed (float): speed for the right track, between -100 (full speed backwards) and 100 (full speed forwards)

#### Halt

Halt all motor controllers, including drive motor, head, neck, and arms.

```
Robot.halt(self)
```

#### Stop

Stop Misty's movement.

```
Robot.stop(self, hold: bool = False)
```

Parameters
* hold (bool, default False): if true, Misty's drive motors remain engaged and attempt to hold the robot in its current position (useful on inclines); should be avoided in most cases
