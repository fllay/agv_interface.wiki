###  &#x1F534; Global planer 
**File location:**

`pico linorobot_ws/src/linorobot/param/navigation/move_base_params.yaml`

**Detail descriptions**

<img width="836" alt="Screen Shot 2563-05-26 at 09 23 11" src="https://user-images.githubusercontent.com/3962267/82854466-b578de80-9f32-11ea-8100-40a1b8e13b74.png">


### &#x1F534;  How to tune `sim time`
**File location:**

`pico linorobot_ws/src/linorobot/param/navigation/base_local_planner_default_params.yaml`

**Detail descriptions**

<img width="819" alt="Screen Shot 2563-05-26 at 09 18 53" src="https://user-images.githubusercontent.com/3962267/82854290-2f5c9800-9f32-11ea-9eb3-46fba1bb66f1.png">

### &#x1F534;  Goal distance tolerance
**File location:**

`pico linorobot_ws/src/linorobot/param/navigation/base_local_planner_default_params.yaml`

**Detail descriptions**

<img width="818" alt="Screen Shot 2563-05-26 at 09 30 31" src="https://user-images.githubusercontent.com/3962267/82854764-9fb7e900-9f33-11ea-894e-3a88a0178237.png">

### &#x1F534;  Edit AMCL 
**File location:**

`pico linorobot_ws/src/linorobot/launch/include/amcl.launch `

**Detail descriptions**


<img width="1124" alt="Screen Shot 2563-05-26 at 09 10 22" src="https://user-images.githubusercontent.com/3962267/82853991-5ff00200-9f31-11ea-9f13-ab136d408d48.png">
<img width="818" alt="Screen Shot 2563-05-26 at 09 10 41" src="https://user-images.githubusercontent.com/3962267/82854000-641c1f80-9f31-11ea-9710-a3369f6f266b.png">
<img width="813" alt="Screen Shot 2563-05-26 at 09 26 52" src="https://user-images.githubusercontent.com/3962267/82854608-1e605680-9f33-11ea-856a-fa9e659253f9.png">
<img width="810" alt="Screen Shot 2563-05-26 at 09 26 59" src="https://user-images.githubusercontent.com/3962267/82854614-21f3dd80-9f33-11ea-8d99-552828bbb093.png">


### &#x1F534;  Laser scan location
**File location:**

`pico linorobot_ws/src/linorobot/launch/include/laser.launch` 

**Detail descriptions**

<img width="800" alt="Screen Shot 2563-05-26 at 09 42 39" src="https://user-images.githubusercontent.com/3962267/82855368-55d00280-9f35-11ea-9a44-7a2b1ba47d15.png">

### &#x1F534;  Change robot maximum speed

**File location:**
pico linorobot_ws/src/linorobot/param/navigation/local_costmap_params.yaml


```
local_costmap:
  global_frame: /odom
  robot_base_frame: /base_footprint
  update_frequency: 1.0 #before 5.0
  publish_frequency: 2.0 #before 2.0
  static_map: false
  rolling_window: true
  width: 2.5 
  height: 2.5
  resolution: 0.05 #increase to for higher res 0.025
  transform_tolerance: 0.5
  cost_scaling_factor: 5
  inflation_radius: 0.55
```

Change ```  width: 2.5  ``` and ```height: 2.5 ``` to adjust speed. The reference is in the link [here](https://answers.ros.org/question/12066/move_basebase_local_planner-maximum-velocity/)

### &#x1F534;  Change robot maximum speed using dynamically reconfigure

When using move base flex with DWA local planner. The following python code can be used to tune the maximum speed on the fly 

```
#!/usr/bin/env python
import rospy
from dynamic_reconfigure.client import Client

def reconfigure_callback(config):
    rospy.loginfo(f"Reconfigure result: {config}")

if __name__ == "__main__":
    rospy.init_node("dynamic_reconfigure_dwa", anonymous=True)

    # Connect to DWAPlannerROS
    client = Client("/move_base_flex/DWAPlannerROS", timeout=30)

    # Set new parameters
    params = {
        "max_vel_trans": 0.15,
        "min_vel_x": 0.1,
        "max_vel_theta": 0.5
    }
    config = client.update_configuration(params)
    rospy.loginfo(f"Updated config: {config}")

    rospy.spin()
```