##Services
#/start_navigation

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

