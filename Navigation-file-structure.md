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

The local and global planners can be specified in `planners:` and `controllers:` respectively. In this example, `GlobalPlanner` is used for global planner while `TebLocalPlannerROS` is used for local planner. There are two local planners are used i.e. `DWAPlannerROS` and `TebLocalPlannerROS`. Parameters for `DWAPlannerROS` and `TebLocalPlannerROS` are in `base_local_planner_default_params.yaml` and `teb_local_planner_params.yaml` respectively.

There are some important parameters to set for local planner, for example `DWAPlannerROS `

```
DWAPlannerROS:
  max_trans_vel: 0.10
  min_trans_vel: -0.05
  max_vel_x: 0.10
  min_vel_x: -0.05
  max_vel_y: 0.0
  min_vel_y: 0.0
  max_rot_vel: 0.50
  min_rot_vel: -0.50
  acc_lim_x: 1.25
  acc_lim_y: 0.0
  acc_lim_theta: 1   #before 3
  acc_lim_trans: 1.25
  latch_xy_goal_tolerance: true
```

The maximum velocity can be set by `max_trans_vel` and `max_vel_x`. However, for `DWAPlannerROS`, these two parameters are not sufficient to control maximum velocity due to  `DWAPlannerROS` maximum velocity calculation. Additional parameters are needed to set in `~/amr_ws/src/linorobot/param/navigation/local_costmap_params.yaml` i.e. `width: 4` and `height: 4` are needed to increase as well. ([https://answers.ros.org/question/12066/move_basebase_local_planner-maximum-velocity/](https://answers.ros.org/question/12066/move_basebase_local_planner-maximum-velocity/))

```
local_costmap:
  global_frame: odom
  robot_base_frame: base_footprint
  update_frequency: 10.0 #before 5.0   1
  publish_frequency: 10.0 #before 2.0   2.0
  static_map: false
  rolling_window: true
  width: 4
  height: 4
  resolution: 0.05 #increase to for higher res 0.025
  transform_tolerance: 0.1
  cost_scaling_factor: 5
  inflation_radius: 0.55
```