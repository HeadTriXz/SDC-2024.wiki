The application's configuration is stored in YAML files within the config directory. These files provide a flexible way
to manage environment-specific settings and defaults. We use the
Omegaconf: https://omegaconf.readthedocs.io/en/ library to load the configuration.

## File Structure

- `config/config.default.yaml`
  This file contains the default configuration values used by all environments.
- `config/config.{ENVIRONMENT}.yaml`
  This file can override the defaults for a specific environment, determined by the `ENVIRONMENT` environment variable. If
  not set, development is assumed.

## Loading and Merging

The config.default.yaml file is loaded first.
If the `ENVIRONMENT` environment variable is set, the corresponding `config/{ENVIRONMENT}.yaml` file is loaded. Values from
this file override any identically named values from config.default.yaml.
Accessing Configuration

The loaded configuration is accessible through the config object within your program. This object behaves like a
dictionary, allowing you to retrieve specific configuration values using key lookups.

```python
from config import config

database_url = config.database_url

if config.debug_mode:
    print("Debug mode is enabled")
```

## Modifying Configuration

The configuration is mutable, meaning you can change the values. You can do this using dot notation. Additionally, you
can save the configuration to the file using the save method on the configuration object. The save function has a single
boolean parameter that determines whether to back up the old configuration file or not. The default value is True.

There's also a rollback function available that will rollback the configuration to the last saved state. This function
has no parameters.

```Python
from config import config

config.database_url = "sqlite://localhost/db.sqlite"
config.save(True)  # Save with backup

config.database_url = "sqlite://localhost/db2.sqlite"
config.rollback()  # Revert to the last saved state

print(config.database_url)  # Output: sqlite://localhost/db.sqlite
```

## Configuration values

The configuration file is divided into a couple of domains. These
domains and their values are described below.

### camera_ids

The camera ids are used to identify the cameras. All three cameras have
there own ids.

| Key    | Default | Description                  |
|--------|---------|------------------------------|
| left   | 0       | The id of the left camera.   |
| center | 0       | The id of the center camera. |
| right  | 0       | The id of the right camera.  |

### calibration

The calibration values are used to calibrate the stitching and
transformation of the images. This section of the config has the
following keys:

| Key                   | Default                   | Description                                            |
|-----------------------|---------------------------|--------------------------------------------------------|
| aruco_dict            | 1 \# DICT_4x4_100         | The aruco dictionary to use for the calibration.       |
| board_height          | 8                         | The height of the calibration board.                   |
| board_width           | 10                        | The width of the calibration board.                    |
| calibration_file      | "${.save_dir}/latest.npz" | The file to save the calibration to.                   |
| max_image_height      | 400                       | The maximum height of the images.                      |
| max_image_width       | 200                       | The maximum width of the images.                       |
| marker_length         | 0.086                     | The length of the markers.                             |
| render_distance       |                           | The distance to render the vanishing line.             |
| front                 | 12.0                      | The distance to render the vanishing line in front.    |
| side                  | 5.0                       | The distance to render the vanishing line on the side. |
| save_dir              | "../data/calibration"     | The directory to save the calibration to.              |
| square_length         | 0.115                     | The length of the squares on the calibration board.    |
| vanishing_line_offset | 0.02                      | The offset of the vanishing line.                      |

### speed_modes

The speed modes are used to set the speed of the kart. this corresponds
to the mode selected on the kart. The options dict contains the max
possible speed for each mode. This can be set directly or by using the
speed_modes section.

| Key            | Default          | Description                      |
|----------------|------------------|----------------------------------|
| selected       | ${.options.slow} | The selected speed mode.         |
| options        |                  | The options for the speed modes. |
| options.slow   | 20               | The speed of the slow mode.      |
| options.normal | 40               | The speed of the normal mode.    |
| options.fast   | 60               | The speed of the fast mode.      |

### image_manipulation

The image manipulation section is used to manipulate the images. These
options are used to preprocess the images before they are used in the
lane assist. The white threshold is the minimum value for the white
parts of the image. The gamma correction is used to correct the gamma of
the image. this is needed due to the difference in brightness of the
cameras.

| Key             | Default | Description                                           |
|-----------------|---------|-------------------------------------------------------|
| gamma           |         | The gamma correction values.                          |
| gamma.enabled   | true    | Whether to enable gamma correction.                   |
| gamma.left      | 0.62    | The left gamma value.                                 |
| gamma.center    | 1.0     | The center gamma value.                               |
| gamma.right     | 0.62    | The right gamma value.                                |
| white_threshold | 180     | The threshold value for the white parts of the image. |

### lane_assist

The lane assist section is used to configure the lane assist. The line
detection section is used to configure the line detection. The line
following section is used to configure the line following. The object
detection section is used to configure the object detection. The speed
limit section is used to configure the speed limit. The traffic light
section

#### line_detection

This part of the configuration is used solely for the line detection.

| Key                                                            | Default                                | Description                                                       |
|----------------------------------------------------------------|----------------------------------------|-------------------------------------------------------------------|
| pixels_in_window                                               | 1                                      | The number of pixels in the window.                               |
| window_margin_growth                                           | 0.25                                   | The margin growth of the window. This is the amount of pixels the |
| window increases if it hasnt found the needed amount of pixels |                                        |                                                                   |
| window_sizing                                                  | The sizing of the window.              |                                                                   |
| window_sizing.height                                           | 0.2                                    | The height of the window in meters.                               |
| window_sizing.width                                            | 0.5                                    | The width of the window in meters.                                |
| thresholds                                                     | The thresholds for the line detection. |                                                                   |
| thresholds.zebra_crossing                                      | 0.02                                   |                                                                   |

The threshold for the zebra crossing. this is in percent

of the images width |
| filtering | The filtering options for the line detection. |
| filtering.active | true | Whether to enable filtering of the image. |
| filtering.rel_height | 0.9 | The relative height of the peaks to filter. |

#### line_following

This part of the configuration is used solely for the line following.

| Key            | Default | Description                            |
|----------------|---------|----------------------------------------|
| requested_lane | 0       | The requested lane.                    |
| initial_speed  | 5       | The initial speed of the kart.         |
| pid            |         | The pid values for the line following. |
| pid.kp         | 1       | The kp value for the pid.              |
| pid.ki         | 0.1     | The ki value for the pid.              |
| pid.kd         | 0.05    | The kd value for the pid.              |

### object_detection

This part of the configuration is used to configure the object
detection.

| Key            | Default               | Description                          |
|----------------|-----------------------|--------------------------------------|
| model_path     | "../models/yolo8s.pt" | The path to the model.               |
| min_confidence | 0.6                   | The minimum confidence of the model. |
| verbose        | false                 | Whether to enable verbose output.    |
| image_size     | 1280                  | The size of the image.               |

### speed_limit

This part of the configuration is used to configure the speed limit.
| Key | Default | Description |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| height_ratio | 3.1 | The height ratio of the sign. |
| min_distance | 3 | The minimum distance to the sign in meters. |
| class_to_speed |
The class to speed mapping. this is the class of the object detection
model. these can be whatever they want. the key is the class of the
object detection and the value

is the speed related to it. |
| class_to_speed.5 | 5 | The speed for class 5. |
| class_to_speed.6 | 10 | The speed for class 6. |

### traffic_light

This part of the configuration is used to configure the traffic light
detection.

| Key          | Default | Description                                          |
|--------------|---------|------------------------------------------------------|
| min_distance | 2       | The minimum distance to the traffic light in meters. |

### overtake

This part of the configuration is used to configure the overtaking
action.

| Key                | Default | Description                                                                          |
|--------------------|---------|--------------------------------------------------------------------------------------|
| consecutive_frames | 3       | The number of consecutive frames the object has to be in the overtaking zone.        |
| min_distance       | 6       | The minimum distance to the object in meters.                                        |
| min_angle          | 250     | The minimum angle to the object in degrees. the minimum angle to check for vehicles. |
| max_angle          | 300     | The maximum angle to the object in degrees.                                          |
| range_threshold    | 3000    | The maximum distance for a lane a object to be to say the lane is in use             |

### crosswalk

This part of the configuration is used to configure the crosswalk
detection.

| Key              | Default | Description                                      |
|------------------|---------|--------------------------------------------------|
| overlap_margin   | 0.2     | The margin of the overlap.                       |
| safe_zone_margin | 0.1     | The margin of the safe zone.                     |
| min_distance     | 3       | The minimum distance to the crosswalk in meters. |

### telemetry

This part of the configuration is used to configure the telemetry
server.

| Key             | Default      | Description                                                                                |
|-----------------|--------------|--------------------------------------------------------------------------------------------|
| enabled         | true         | Whether to enable the telemetry server.                                                    |
| server          |              | The server configuration.                                                                  |
| server.port     | 8000         | The port of the server.                                                                    |
| server.host     | 0.0.0.0      | The host of the server.                                                                    |
| server.root_url | 192.168.1.89 | the ip or hostname of the server. Used for the connection to the server from the frontend. |

### dynamic_speed

This part of the configuration is used to configure the dynamic speed.

| Key                  | Default | Description                           |
|----------------------|---------|---------------------------------------|
| friction_coefficient | 0.9     | The friction coefficient of the kart. |
| static               | false   | Whether to enable static speed.       |
| static_speed         | 10      | The static speed of the kart.         |

### lidar

This part of the configuration is used to configure the lidar.

| Key                         | Default | Description                                       |
|-----------------------------|---------|---------------------------------------------------|
| port_name                   | "COM4"  | The port name of the lidar.                       |
| min_distance                | 500     | The minimum distance of the lidar.                |
| max_distance_between_points | 1000    | The maximum distance between points of the lidar. |
