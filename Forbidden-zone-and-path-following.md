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

We create a ros node in `path_nav.py` to execute the `exe_path` action.

```python
#!/usr/bin/env python
import rospy

# Brings in the SimpleActionClient
import actionlib

# Brings in the messages used by the fibonacci action, including the
# goal message and the result message.

import mbf_msgs.msg as mbf_msgs
from mbf_msgs.msg import ExePathAction
from mbf_msgs.msg import ExePathResult
from mbf_msgs.msg import ExePathGoal

from geometry_msgs.msg import PoseStamped
from geometry_msgs.msg import Pose
from geometry_msgs.msg import PoseArray
from nav_msgs.msg import Path


def callback(data):

    global p_init 
    p_init = data
    

def callbackPath(data):
    #print(data.poses)
    ppaths = data.poses
    ppaths.insert(0,p_init)

    ii = 0
    usr_path = Path()


    
    for pp in ppaths:
        #print(pp)
        pose = PoseStamped()
        pose.header.seq = ii
        pose.header.frame_id = 'map'
        pose.pose.position.x = pp.position.x
        pose.pose.position.y =  pp.position.y
        pose.pose.position.z =  pp.position.z

        pose.pose.orientation.x = pp.orientation.x
        pose.pose.orientation.y = pp.orientation.y
        pose.pose.orientation.z = pp.orientation.z
        pose.pose.orientation.w = pp.orientation.w
        usr_path.poses.append(pose)
        ii = ii + 1

    goal = ExePathGoal(path=usr_path)

    ret = client.send_goal_and_wait(goal)
    outcome = client.get_result().outcome


def path_client():
    # Creates the SimpleActionClient, passing the type of the action
    # (FibonacciAction) to the constructor.
    global client
    client = actionlib.SimpleActionClient('/move_base_flex/exe_path', ExePathAction)
    rospy.Subscriber("robot_pose_p", Pose, callback)
    rospy.Subscriber("path_to_follow", PoseArray, callbackPath)
    

    # Waits until the action server has started up and started
    # listening for goals.
    client.wait_for_server()
    print("Server is up")
 
    outcome = 0

    rospy.spin()
   

    
    return outcome  

if __name__ == '__main__':
    try:
        # Initializes a rospy node so that the SimpleActionClient can
        # publish and subscribe over ROS.
        rospy.init_node('path_client')
        path_client()
       
    except rospy.ROSInterruptException:
        print("program interrupted before completion")
```

This node, `path_nav`, is launch from the launch file in `/home/pi/linorobot_ws/src/agv_interface/launch/path.launch` 
```
<launch>
    <node pkg="agv_interface" name="path_nav" type="path_nav.py" output="screen">
    </node>
</launch>
```

and it is included in `/home/pi/linorobot_ws/src/linorobot/launch/navigate.launch ` as following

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

    <include file="/home/pi/linorobot_ws/src/agv_interface/launch/path.launch" />	
</launch>
```
`path_nav` node subscribes `path_to_follow` topic of type `geometry_msgs/PoseArray`. This array of poses is a path to follow. 

![](https://github.com/fllay/figures/blob/main/agvinterface/Screen%20Shot%202565-04-05%20at%2015.19.50.png?raw=true)


## Virtual fences in `json` field

```
 "fobidenzone": [
        {
            "list": [
                [
                    {
                        "x": 0.0,
                        "y": 0.0,
                        "z": 0.0
                    },
                    {
                        "x": 0.0,
                        "y": 0.0,
                        "z": 0.0
                    }
                ],
                [
                    {
                        "x": 0.24732303368407466,
                        "y": -0.3705719307468539,
                        "z": 0.0
                    },
                    {
                        "x": 0.24732303368407466,
                        "y": 0.4784905819051632,
                        "z": 0.0
                    }
                ],
                [
                    {
                        "x": 0.8466980426154581,
                        "y": -0.51357193287772,
                        "z": 0.0
                    },
                    {
                        "x": 0.8638230428706406,
                        "y": 0.8359905872323283,
                        "z": 0.0
                    }
                ],
                [
                    {
                        "x": 0.8980730433810054,
                        "y": 0.7913030865664327,
                        "z": 0.0
                    },
                    {
                        "x": 1.7885730566504894,
                        "y": 0.7198030855009997,
                        "z": 0.0
                    }
                ]
            ]
        }
    ]
```