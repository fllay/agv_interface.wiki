# Forbidden zone
For zoning we will use [https://github.com/GMahmoud/virtual_costmap_layer](https://github.com/GMahmoud/virtual_costmap_layer) and it also needs [https://github.com/GMahmoud/custom_msgs_demo](https://github.com/GMahmoud/custom_msgs_demo). Note that we need to delete these two lines from `CMakeList.txt`.

```
# ##############################################################################
# Setup version
file(STRINGS ${CMAKE_SOURCE_DIR}/VERSION version)
message(STATUS "Read version from file: ${version}")
```

Otherwise, we will get compile error.

`virtual_costmap_layer` is a custom cost map layer as specified in [http://wiki.ros.org/costmap_2d/Tutorials](http://wiki.ros.org/costmap_2d/Tutorials). However, `virtual_costmap_layer` will be listening to two topics specified in `/home/pi/linorobot_ws/src/linorobot/param/navigation/costmap_common_params.yaml` to dynamically change obstacles and zone. 

```
obstacle_range: 2.5
raytrace_range: 3.0
footprint: [[-0.10, -0.10], [-0.10, 0.10], [0.10, 0.10], [0.10, -0.10]]
inflation_radius: 0.55
transform_tolerance: 0.5

observation_sources: scan
scan:
  data_type: LaserScan
  topic: scan
  marking: true
  clearing: true

map_type: costmap

obstacles:
   observation_sources: scan
   scan: {data_type: LaserScan, topic: /scan, marking: true, clearing: true, expected_update_rate: 0}

virtual_layer:
  enabled:              true
  zone_topics:          [/virtual_costamp_layer/zone]
  obstacle_topics:      [/virtual_costamp_layer/obsctacles]
  one_zone:             true
  forms:
     - [-0.0, -3.16]
     - [[0.0, -3.16]]
     - [[0, -3.2],[0.5, -3.2]]
```

There are two topics to set zone and obstacle objects i.e. `/virtual_costamp_layer/zone` and `/virtual_costamp_layer/obsctacles` respectively. 

To include the `virtual_costamp_layer` to the global cost map, we need to edit `global_costmap_params.yaml` in the following.

```
global_costmap:
  global_frame: map
  robot_base_frame: base_footprint
  update_frequency: 5.0 #before: 1.0
  publish_frequency: 5.0 #before 0.5
  static_map: true
  transform_tolerance: 0.5
  cost_scaling_factor: 10.0
  inflation_radius: 0.55
  plugins:
    - { name: obstacles, type: "costmap_2d::VoxelLayer"}
    - { name: static_layer, type: "costmap_2d::StaticLayer" }
    - { name: virtual_layer, type: "virtual_costmap_layer::VirtualLayer" }
    - { name: inflation_layer, type: "costmap_2d::InflationLayer" }
```

We need to add `plugins` in this order otherwise it will not work. The `inflation_layer` have to be the last line so that our custom layer will be inflated. The obstacles can be tested by publishing to either `/virtual_costamp_layer/zone` or `/virtual_costamp_layer/obsctacles`

```
rostopic pub /virtual_costamp_layer/obsctacles custom_msgs/Obstacles 'list: [form: [{x: -1.0, y: 0, z: 0.5}], form: [{x: -0.5, y: -1, z: 0.0}, {x: -0.5, y: 1.0, z: 0.0}]]'
```

It can be more than an obstacle in the list. In this example, there are two objects. A circle, `form: [{x: -1.0, y: 0, z: 0.5}]` and a line `form: [{x: -0.5, y: -1, z: 0.0}, {x: -0.5, y: 1.0, z: 0.0}]]` .

The following figures show global cost map 


A map            |  A map with global cost map
:-------------------------:|:-------------------------:
![](https://github.com/fllay/figures/blob/main/agvinterface/Screen%20Shot%202565-04-04%20at%2022.47.56.png?raw=true)  |  ![](https://github.com/fllay/figures/blob/main/agvinterface/Screen%20Shot%202565-04-04%20at%2022.48.05.png?raw=true)
 
After we add a line into the map and set it as an obstacle, the cost map will look like in the figure below.

Draw a line on the map           | The updated global cost map with an obstacle
:-------------------------:|:-------------------------:
![](https://github.com/fllay/figures/blob/main/agvinterface/Screen%20Shot%202565-04-04%20at%2022.49.17.png?raw=true)  |  ![](https://github.com/fllay/figures/blob/main/agvinterface/Screen%20Shot%202565-04-04%20at%2022.49.28.png?raw=true)

The obstacle can be tested by navigating around the obstacle. It can be seen from the figure below that the robot is navigated around the obstacle.


![](https://github.com/fllay/figures/blob/main/agvinterface/Screen%20Shot%202565-04-04%20at%2022.51.04.png?raw=true)

It can be clearly seen from the following figure that the robot move around the obstacle. 


![](https://github.com/fllay/figures/blob/main/agvinterface/Screen%20Shot%202565-04-04%20at%2022.57.02.png?raw=true)

# Path following

We will use `move_base_flex` instead of `move_base` since it is more flexible. In `move_base_flex`, there is an action called `exe_path` to follow a custom path as shown in figure below.

![](https://github.com/fllay/figures/blob/main/agvinterface/Screen%20Shot%202565-04-05%20at%2014.58.01.png?raw=true)