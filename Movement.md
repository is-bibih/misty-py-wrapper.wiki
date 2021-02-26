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
            degrees:
                pitch: -40 (up) to 26 (down)
                roll: -40 (left) to 40 (right)
                yaw: -81 (right) to 81 (left)
            radians:
                pitch: -0.1662 (up) to 0.6094 (down)
                roll: -0.75 (left) to 0.75 (right)
                yaw: -1.57 (right) to 1.57 (left)
            position:
                pitch: -5 (up) to 5 (down)
                roll: -5 (left) to 5 (right)
                yaw: 5 (right) to 5 (left)
            Parameters
                pitch (float): up/down position
                roll (float): tilt ("ear to shoulder") position
                yaw (float): left/right position
                velocity (float, default 10): percentage of max velocity for movement
                duration (float, default None): time in s for duration of movement
                units (str, default 'degrees'): unit for position values ('degrees', 'radians' or 'position')

## Arm

## BothArms

## DrivingMixin