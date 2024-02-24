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

Most of navigation parameters will be in `move_base_2wd.launch`. The robot is navigated by using `move base flex` package as in the following `move_base_2wd.launch` file

```
<launch>

  <node name="move_base_flex" pkg="mbf_costmap_nav" type="mbf_costmap_nav" required="true" output="screen">
        <rosparam file="$(find linorobot)/param/navigation/costmap_common_params.yaml" command="load" ns="global_costmap" />
        <rosparam file="$(find linorobot)/param/navigation/costmap_common_params.yaml" command="load" ns="local_costmap" />
        <rosparam file="$(find linorobot)/param/navigation/local_costmap_params.yaml" command="load" />
        <rosparam file="$(find linorobot)/param/navigation/global_costmap_params.yaml" command="load" />
        <rosparam file="$(find linorobot)/param/navigation/base_local_planner_default_params.yaml" command="load" />
        <rosparam file="$(find linorobot)/param/navigation/move_base_mbf.yaml" command="load" />
        <rosparam file="$(find linorobot)/param/navigation/teb_local_planner_params.yaml" command="load" />
  </node>

  <node name="move_base_legacy_relay" pkg="agv_interface" type="mbf_relay.py"/>
</launch>
```

Local and global planner can be specified in  `/home/pi/amr_ws/src/linorobot/param/navigation/move_base_mbf.yaml`

```
#planners:
#  - name: NavfnROS
#    type: navfn/NavfnROS

planners:
  - name: GlobalPlanner
    type: global_planner/GlobalPlanner

#controllers:
#  - name: DWAPlannerROS
#    type: dwa_local_planner/DWAPlannerROS

controllers:
  - name: TebLocalPlannerROS
    type: teb_local_planner/TebLocalPlannerROS

controller_frequency: 5.0
controller_patience: 15.0

planner_frequency: 0.5
planner_patience: 5.0

oscillation_timeout: 10.0
oscillation_distance: 0.2

shutdown_costmaps: false

conservative_reset_dist: 0.1 #distance from an obstacle at which it will unstuck itself

cost_factor: 0.80
neutral_cost: 50
lethal_cost: 253

orientation_mode: 3
use_quadratic: false 
```

The local and global planners can be specified in `planners:` and `controllers:` respectively. In this example, `GlobalPlanner` is used for global planner while `TebLocalPlannerROS` is used for local. planner. Parameters for `GlobalPlanner` and `TebLocalPlannerROS` are in `base_local_planner_default_params.yaml` and `teb_local_planner_params.yaml` respectively.
