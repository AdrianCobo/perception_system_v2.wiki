comandos:

# Mapear:
```shell
ros2 launch oak_d_camera multicam.launch.py
ros2 launch perception_system_v2 spawn_systems.launch.py
ros2 launch rslidar_sdk start.launch.py
ros2 launch computer_vision pcl_sync.launch.py
ros2 launch perception_system_v2 lidarslam_cam_and_lid.launch.py
ros2 bag record /computer_vision/pcl_sync /rslidar_points
```

# Reproducir rosbag para mapear:
```shell
ros2 launch oak_d_camera multicam.launch.py
ros2 launch perception_system_v2 spawn_systems.launch.py
ros2 launch perception_system_v2 lidarslam.launch.py
rviz2
ros2 bag play rosbag2_2025_03_07-12_01_20/
```

## Comparar .pcds
```shell
ros2 run computer_vision plcSyncIcppclfrompcd
rviz2
```

## Instalar lidarslam_ros2:
Si estás en ubuntu 24
```shell
sudo apt install libg2o-dev
```
y sigue la [documentación oficial](https://github.com/rsasaki0109/lidarslam_ros2)