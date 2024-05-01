# Lane Assist

The Lane Assist System is a crucial element of the car's functionality, designed to maintain the vehicle within the
designated lane. The system is composed of three main parts:

- Lane detection
- Path planning
- Path following

The Lane Detection system employs basic computer vision algorithms to identify the lanes on the road. The Path Planning
system generates a simple centerline between the detected lanes, which serves as the path that the car should follow.
The Path Following system, implemented using a PID controller, is responsible for ensuring that the car adheres to the
planned path.

## System Initialization

Before running the Lane Detection system, several other systems need to be initialized. These include:

- SpeedController
- CANController
- ImageGeneration
- PathFollower
- ImageCalibration
- TelemetryServer

Once these systems are initialized, the Lane Assist system can be activated. This system coordinates the different
subsystems to keep the car in the correct lane.

### Example

The following example demonstrates how to initialize and start the Lane Assist system. This example includes the minimum
required systems to run the Lane Assist system.

```python
from config import config
from driving.can import CANController, get_can_bus
from driving.speed_controller import SpeedController
from lane_assist.helpers import td_stitched_image_generator
from lane_assist.lane_assist import LaneAssist
from lane_assist.line_following.path_follower import PathFollower
from lane_assist.stopline_assist import StopLineAssist
from pathlib import Path
from utils.calibration_data import CalibrationData
from utils.video_stream import VideoStream
from telemetry.app import TelemetryServer
from constants import CameraResolution

### Initialize Cameras
cam_left = VideoStream(config.camera_ids.left, resolution=CameraResolution.NHD)
cam_center = VideoStream(config.camera_ids.center, resolution=CameraResolution.HD)
cam_right = VideoStream(config.camera_ids.right, resolution=CameraResolution.NHD)

### Initialize vehicle systems
can_bus = get_can_bus()
can_controller = CANController(can_bus)
speed_controller = SpeedController(can_controller)

### Initialize other systems
telemetry_server = TelemetryServer()
calibration = CalibrationData.load(Path(config.calibration.calibration_file))
path_follower = PathFollower(1, 0.01, 0.05)
stop_line_assist = StopLineAssist(speed_controller, calibration)

### Initialize Lane Assist
lane_assist = LaneAssist(
    td_stitched_image_generator(calibration, cam_left, cam_center, cam_right, telemetry_server),
    stop_line_assist,
    path_follower,
    speed_controller,
    telemetry_server,
    calibration
)

can_controller.start()
speed_controller.start()
telemetry_server.start()
lane_assist.start()
```

## Lane Assist Subsystems

The Lane Assist system comprises several subsystems: Lane Detection, Path Generation, and Path Following. Each of these
subsystems can be used independently, but it is recommended to use them together through the `LaneAssist` class for
optimal performance.

### Lane Detection

The Lane Detection system uses relatively simple algorithms to detect the correct lines on the road and filter out all
other lines. The system follows these steps:

1. Stitch and transform the frames from the different cameras
2. Threshold the images to keep only the white pixels
3. Filter the images to only keep wanted pixels
4. Detect the lines using n-window search
5. Filter the detected lines to only the relevant lines

The Lane Detection system is implemented in the `lane_assist.line_detection` module. This module contains all the
functions needed to detect and filter all lines, including the driving lines and stop lines.

#### Example

The Lane Detection system can be run separately from the other parts of the Lane Assist system. The following code block
demonstrates how to do this.

```python 
import cv2

from config import config
from lane_assist.line_detection.line_detector import filter_lines, get_lines, get_stoplines
from pathlib import Path
from utils.calibration_data import CalibrationData

img = cv2.imread("images/top_down.jpg", cv2.IMREAD_GRAYSCALE)
calibration = CalibrationData.load(Path(config.calibration.calibration_file))

lines = get_lines(img, calibration)  # get the vertical lines in the image
filtered_lines = filter_lines(lines, img.shape[1] // 2)  # get the lines of current road
stoplines = get_stoplines(img, filtered_lines, calibration)  # get the stoplines
```

### Path Planning

The Path Planning system generates a simple centerline between the detected lanes. This system is implemented in
the `lane_assist.line_following.path_generator` module, which contains all the functionality to generate the path the
car should follow.

#### Path

The `get_driving_path` function returns an object of type `Path`. This class has several features. It can provide the
radius of the path in meters and all the points that are in this path.

##### Interface

The `Path` class represents a path to follow. It holds the path points (as a NumPy array) and the radius.

**Attributes:**

* `points: np.ndarray`: The points of the path (shape: (N, 2)).
* `radius: float`: The radius of the path in meters.

**Methods:**

* `__init__(self, calibration: CalibrationData, points: np.ndarray) -> None`: Initializes the path.
* `__fit_curve(self) -> None`: (Internal method) Fits a curve to the points.
* `__repr__(self) -> str`: (Internal method) Returns the representation of the path.
* `__str__(self) -> str`: (Internal method) Returns the string representation of the path.

#### Example

To generate a correct driving path, we need to have some lines to follow. If there are more than two lines, you can
select which lane you want to drive on. The system will then try to go to this lane if it is detected. This will leave
you with a `Path` object.

```python 
from lane_assist.line_following.path_generator import generate_driving_path

lines = ...
path = generate_driving_path(lines, 0)
```

### Path Following

The Path Following system uses a PID controller to keep the car on the path that has been generated. The PID controller
is implemented in the `lane_assist.line_following.path_follower` module. This module contains all the functionality to
follow the path that has been generated. The `lane_assist.line_following.dynamic_speed` module is responsible for
calculating the speed based on the curvature of the path.
