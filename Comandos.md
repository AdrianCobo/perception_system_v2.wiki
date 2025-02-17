comandos:
```shell
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$( xacro ./src/perception_system_v2/description/soporte.xacro )" # lanza el xacro del sistema
ros2 run joint_state_publisher_gui joint_state_publisher_gui # nodo que actualiza las transformadas del sistema
ros2 launch oak_d_camera multicam.launch.py # lanza varias camaras a la vez
ros2 launch computer_vision cv.launch.py # nodo que sincroniza las imagenes de profundidad de las camaras
ros2 launch computer_vision depth2pcl.launch.py # nodo que pasa de depth sincronizadas a PCL
```

# lanzar sistema actual:
```shell
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$( xacro ./src/perception_system_v2/description/soporte.xacro )" # lanza el xacro del sistema
ros2 run joint_state_publisher_gui joint_state_publisher_gui # nodo que actualiza las transformadas del sistema
ros2 launch oak_d_camera multicam.launch.py # lanza varias camaras a la vez
ros2 launch computer_vision pcl_sync.launch.py # pcl sync
ros2 launch perception_system_v2 lidarslam.launch.py # lidarslam_ros2
```

## Instalar lidarslam_ros2:
Si estás en ubuntu 24
```shell
sudo apt install libg2o-dev
```
y sigue la [documentación oficial](https://github.com/rsasaki0109/lidarslam_ros2)