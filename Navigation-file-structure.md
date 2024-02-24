## Services
# `/start_navigation`

`service_start_nav=rospy.Service('start_navigation', navigatesrv, turn_nav_on_off)`

`navigatesrv.srv`

```
int32 onezero
string map_file
---
string turn
```

This service launches  `navigate.launch`  with its `map_files` argument i.e. 
```
cli_args = ["/home/pi/amr_ws/src/linorobot/launch/navigate.launch", "map_file:=/home/pi/amr_ws/src/linorobot/maps/" + nav_status["mapname"]>
```
There are three tasks in  `/home/pi/amr_ws/src/linorobot/launch/navigate.launch`

* Loading a map and publishing the map (`map_server`) package
* Robot location (`amcl.launch`)
* Controlling robot movement (`move_base_$(env LINOBASE).launch` in diff drive robot `move_base_2wd.launch`) 

The content of `/home/pi/amr_ws/src/linorobot/launch/navigate.launch` is in the following:

```
<launch>
    <!-- Map server -->
    <arg name="map_file" default="$(find linorobot)/maps/house.yaml"/>
    <node pkg="map_server" name="map_server"  type="map_server" args="$(arg map_file)" />

    <!-- AMCL used for localization -->
    <include file="$(find linorobot)/launch/include/amcl.launch" />
    
    <!-- Calls navigation stack packages for compatible Linorobot base -->
    <!-- Takes reference from env variable LINOBASE. ie. export LINOBASE=2wd -->
    <include file="$(find linorobot)/launch/include/move_base/move_base_$(env LINOBASE).launch" />
</launch>
```

