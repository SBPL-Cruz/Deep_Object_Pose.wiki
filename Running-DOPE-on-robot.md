Welcome to the Deep_Object_Pose wiki!

Running DOPE on robot :  

On the robot do :
```
1. roslaunch freenect_launch freenect_tf_prefix.launch camera:=head_camera publish_tf:=false
```
 
On your machine do :
```  
1. export ROS_MASTER_URI=http://192.168.1.168:11311
2. Launch URDF package to get transforms - 
roslaunch cruzr_gazebo rviz.launch urdf:=cruzr_gazebo_hand_kinect.urdf rviz_config:=cruzr_obj_detection.rviz
3. Launch segmentation package - roslaunch obj_recognition robot_perception.launch. This will transform point cloud to world and also publish table point cloud and table centroid coordinates
4. Launch object recognition - rosrun dope doper.py
```