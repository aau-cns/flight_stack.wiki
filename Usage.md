# Usage Tutorial

**WIP**

### General Usage
The CNS Flight Stack is setup through ROS1 and provides a single launchfile per configuration group:
- [`fs_sensors.launch`](https://github.com/aau-cns/flight_stack/tree/main/src/flightstack/flightstack_bringup/launch/fs_sensors.launch) for all [sensors](./Configuration%3ASensors)
- [`fs_estimation.launch`](https://github.com/aau-cns/flight_stack/tree/main/src/flightstack/flightstack_bringup/launch/fs_estimation.launch) for all [estimators](./Configuration%3AEstimation)
- [`fs_navigation.launch`](https://github.com/aau-cns/flight_stack/tree/main/src/flightstack/flightstack_bringup/launch/fs_navigation.launch) for the [mission navigator](./Configuration%3ANavigation)
- [`fs_safety.launch`](https://github.com/aau-cns/flight_stack/tree/main/src/flightstack/flightstack_bringup/launch/fs_sensors.launch) for all [safety modules](./Configuration%3ASafety)
- [`fs_recording.launch`](https://github.com/aau-cns/flight_stack/tree/main/src/flightstack/flightstack_bringup/launch/fs_recording.launch) for the [data recording](./Configuration%3ADataStorage)
- [`fs_operator.launch`](https://github.com/aau-cns/flight_stack/tree/main/src/flightstack/flightstack_bringup/launch/fs_operator.launch) for all [sensors](./Configuration%3ASensors)

To startup the flight stack, launch all these launchfiles with
```bash
roslaunch flightstack_bringup fs_<GROUP>.launch
```

### Launch Scripts
If you have _tmux_ installed, you can easier launch the CNS Flight Stack with the provided [launch scripts](https://github.com/aau-cns/flight_stack/tree/main/src/flightstack/flightstack_scripts/launch_scripts/). We currently provide a dual-platform setup:

```bash
# Device 1, e.g. ssh core@DEVICE1 if using SkiffOS
roscd flightstack_scripts/launch_scripts
./flightstack_dev1.sh
# Device 2,  e.g. ssh core@DEVICE2 if using SkiffOS
roscd flightstack_scripts/launch_scripts
./flightstack_dev2.sh

# Start Operator on Device 1, thus new ssh session to device1
roscd flightstack_scripts/launch_scripts
./flightstack_op.sh
 ```

 **WIP**: _separate single/multi platform launch scripts will be provided in due time_

Once everything is started, switch to the terminal with the operator and follow the UI there.
