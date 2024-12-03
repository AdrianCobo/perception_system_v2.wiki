## 20/11/2024
Hoy me he reunido con mis profesores para definir el plan de trabajo del TFM. También he revisado la documentación y api de las cámaras que vamos a emplear y he probado a ejecutar el [paquete](https://github.com/jmguerreroh/oak_d_lite_camera_ros2) que ha hecho mi profesor para las cámaras. Ahora la idea es intentar generalizar su paquete para que con un parámetro podamos decidir si queremos que se lance con una cámara o múltiples a la vez. He visto un ejemplo de como hacer esto en c++ [aquí](https://github.com/luxonis/depthai-core/blob/main/examples/mixed/multiple_devices.cpp)

## 22/11/2024

Hoy nos hemos reunido para ver como podemos integrar el TFM en futuros planes de investigacion con el grupo de Robotics labs de la urjc. Tambien he conseguido lanzar 2 cámaras a la vez. 

Al intentar poner una tercera camara, como la nuc solo tiene 4 usbs y estaba usando 2 para 2 camaras y los otros dos para el teclado y raton se me ha ocurrido usar un hub para la tercera y el raton pero me daba error al lanzar las 3 camaras diciendo que ya habia una camara en uso. Como me ha parecido raro, he probado a conectar 3 camaras directametne sin el hub y usar solo el teclado y si ha funcionado. Esto nos podria indicar que no se puede usar un hub usb para conectar camaras o al menos no el que he empleado. Por esto tengo que usar ssh para conectarme desde otro ordenador a la nuc y tener los usbs libres para las camaras.

## 22/11/2024

Hoy he empezado con el urdf del sistema de percepción, he puesto los cambios del paquete de la oak en otra rama para el caso de multicamara y tambien he probado a lanzar las 4 camaras a la vez pudiendo visualizar el resultado de todas las camaras en rviz2:  
![4camaras](https://github.com/user-attachments/assets/89483f5f-ba82-4468-8031-70c111f41668)

resultado URDF V1:  
![urdf_v1](https://github.com/user-attachments/assets/87a5365c-a78a-4d63-89a9-b22063380a78)

El proximo dia tengo que tratar de lanzar los pointcloud con cada camara y en el correcto frame (el del urdf)