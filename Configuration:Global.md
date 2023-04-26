# Global Configuration

Some parameters or variables are used in different places across the CNS flight stack. To set these once, modify the `<CONFIG>_vars.env` file inside your [configs folder].

[configs folder]: https://github.com/aau-cns/flight_stack/tree/main/src/flightstack/flightstack_bringup/configs/global/

When the flight stack is launched with its launch scripts (see [Usage](./Usage)), this global environment file is automatically sourced.

## ROS Topics Parameters

- `FS_OPTITRACK_OBJECT_NAME`: name of the object in OptiTrack (or other motion capturing system)
- `FS_ESTIMATOR_USE_GNSS`: (_currently unused_) set to `true` if GNSS-based flight is selected
- `FS_ESTIMATOR_NODE_NAME`: node name of the estimator used, see also [Configuration:Estimator](./Configuration%3AEstimation)

## Data Recording Parameters

Additional topics for recording can also be set here, to simplify the configuration:

- `FS_RECORD_ADD_DEV<N>_ESTIMATOR`: additional estimator/node-based topics
- `FS_RECORD_ADD_DEV<N>_SENSOR`: additional sensor topics
- `FS_RECORD_ADD_DEV<N>_CAM`: additional camera topics

By setting these variables, it is not necessary to modify the data-recording and -storing scripts. 