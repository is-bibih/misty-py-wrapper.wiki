# Navigation

This module provides an interface for Misty's SLAM and camera functions. This includes mapping and tracking. The documentation for Misty's corresponding API functionality can be found at https://docs.mistyrobotics.com/misty-ii/rest-api/api-reference/#navigation

Currently, only the functions related to mapping are implemented. These are found in the `MappingMixin` class, from which the `Robot` class inherits.

## MappingMixin

Provides Misty's mapping functions, which include creating, selecting and deleting SLAM maps.

### Functions

#### Delete SLAM map

Delete one of Misty's saved SLAM maps.

```
Robot.delete_slam_map(self, key: str)
```

Parameters
* key (str): unique key identifier for map

#### Get map

Obtain occupancy grid data for currently active map.

```
Robot.get_map(self)
```

Values for occupancy grid:
* 0: unknown
* 1: open
* 2: occupied
* 3: covered

#### Get current SLAM map

Obtain key for currently active map.

```
Robot.get_current_slam_map(self)
```

#### Get SLAM maps

Obtain a list of keys and names for existing maps.

```
Robot.get_slam_maps(self)
```

#### Rename SLAM map

Rename the existing map corresponding to the given key.

```
Robot.rename_slam_map(self, key: str, name: str)
```

Paremeters
* key (str): unique key identifier for map
* name (str): new name for the map corresponding to key

#### Start mapping

Begin mapping for an area.

```
Robot.start_mapping(self)
```

#### Stop mapping

Stop mapping process.

```
Robot.stop_mapping(self)
```
