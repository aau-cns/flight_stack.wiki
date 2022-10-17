# Flight Safety Configuration

### Landing Detection
The [takeoff and landing detector](https://github.com/aau-cns/to_landing_detector) is a module to
- detect the flatness before takeoff
- detect a successful takeoff
- detect a landing

Currently, for full functionality, this module requires at least 1 IMU and 1 AGL (e.g., LRF) or 1 pressure sensor (less accurate). All configuration parameters are set in the safety launchfile [`src/flightstack/flightstack_bringup/launch/fs_safety.launch`](https://github.com/aau-cns/flight_stack/tree/main/src/flightstack/flightstack_bringup/launch/fs_safety.launch#L31)
- `toland_imu`: topic for the IMU
- `toland_agl`: topic for the AGL sensor, e.g. lrf
- `angle_threshold`: threshold for violating "ground flatness"
- `distance_threshold`: threshold for violating "being on ground" (due to sensor mounting)

Further [launch parameters](https://github.com/aau-cns/to_landing_detector#ros-parameters), e.g. sensor calibration, can also be added there.

### Estimator Supervisor
WIP

### Watchdog
WIP, see also [configuration of sensors](./Configuration%3ASensors)
