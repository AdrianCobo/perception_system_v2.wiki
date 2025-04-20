## 20/11/2024

Hoy me he reunido con mi tutor para definir el plan de trabajo del TFM. También he revisado la documentación y la API de las cámaras que vamos a emplear y he probado a ejecutar el [paquete](https://github.com/jmguerreroh/oak_d_lite_camera_ros2) que ha hecho mi profesor para las cámaras. Ahora la idea es intentar generalizar su paquete para que, con un parámetro, podamos decidir si queremos que se lance con una cámara o múltiples a la vez. He visto un ejemplo de cómo hacer esto en C++ [aquí](https://github.com/luxonis/depthai-core/blob/main/examples/mixed/multiple_devices.cpp).

## 22/11/2024

Hoy nos hemos reunido para ver cómo podemos integrar el TFM en futuros planes de investigación con el grupo de Robotics Labs de la URJC. También he conseguido lanzar 2 cámaras a la vez.

Al intentar poner una tercera cámara, como la NUC solo tiene 4 USBs y estaba usando 2 para 2 cámaras y los otros dos para el teclado y ratón, se me ha ocurrido usar un hub para la tercera y el ratón, pero me daba error al lanzar las 3 cámaras diciendo que ya había una cámara en uso. Como me ha parecido raro, he probado a conectar 3 cámaras directamente sin el hub y usar solo el teclado, y sí ha funcionado. Esto nos podría indicar que no se puede usar un hub USB para conectar cámaras, o al menos no el que he empleado. Por esto tengo que usar SSH para conectarme desde otro ordenador a la NUC y tener los USBs libres para las cámaras.

## 03/12/2024

Hoy he empezado con el URDF del sistema de percepción. He puesto los cambios del paquete de la OAK en otra rama para el caso de multicámara y también he probado a lanzar las 4 cámaras a la vez, pudiendo visualizar el resultado de todas las cámaras en RViz2:  
![4camaras](https://github.com/user-attachments/assets/89483f5f-ba82-4468-8031-70c111f41668)

Resultado URDF V1:  
![urdf_v1](https://github.com/user-attachments/assets/87a5365c-a78a-4d63-89a9-b22063380a78)

El próximo día tengo que tratar de lanzar los pointclouds con cada cámara y en el frame correcto (el del URDF).

## 09/11/2024

Hoy he corregido los frames del Xacro (conectar al URDF con el padre del frame de la cámara, no con el frame del PCL final) y he probado a lanzar el PCL con 4 cámaras a la vez. Tiene un coste computacional muy alto, por lo que no se llegan a ver ni en RViz2 los 4 PCL a la vez, solo se ven 3 y no funciona bien RViz2. Hay que pensar otra forma de crear el PCL. También he actualizado el paquete `oak-d-camera` para que sea más eficiente lanzar el PCL (al eliminar el nodo `metrics` en cada cámara, ya que este genera la imagen de profundidad que ya tengo y me lo puedo saltar).

![Screenshot from 2024-12-09 15-12-58](https://github.com/user-attachments/assets/3d6c76df-0f95-4831-a2cd-db6317289cdc)

## 12/12/2024

Hoy he probado a usar un hub mejor para conectar las cámaras y funciona: era el hub anterior el problema. También he probado a usar un cable Ethernet CAT-6 y CAT-7 para ver si era este el causante del problema de visualización de los pointclouds de las 4 cámaras (no era capaz de ver las 4 a la vez de forma fluida), y no. 

Hemos decidido crear nuestro propio nodo que genere el pointcloud basado en las imágenes de profundidad de las 4 imágenes obtenidas de las cámaras. Esto ha sido lo que más tiempo me ha llevado hoy y va a ser mi trabajo para los próximos días.

## 29/01/2025 

Hoy he estado trabajando en el sincronizador de imágenes de profundidad. Falta aún terminarlo.

## 31/01/2025 

Hoy he terminado el sincronizador de imágenes de profundidad y un nodo para pasar de imágenes de profundidad a pointclouds, pero tengo un problema con este último. Básicamente, parece que la imagen tiene una resolución demasiado grande como para poder publicar la nube de puntos de forma fluida, ya que va a trompicones. 

He probado a usar walltimers para publicar a 20 fps la nube de puntos, y no cada vez que recibo la imagen de profundidad, pero no ha valido. Es por esto que el próximo día probaré a reducir la resolución de la imagen para ver si así obtenemos mayor fluidez.

## 03/02/2025

Hoy he estado centrándome en optimizar el nodo que pasa de imágenes de profundidad a pointcloud. Las optimizaciones realizadas han sido: paralelizar las iteraciones del bucle `for` utilizando la librería OpenMP, reservar memoria del pointcloud sabiendo que voy a tener un punto por cada píxel, y usar punteros en lugar de la función de OpenCV `.at` para examinar el valor de cada píxel. El resultado ha sido una mejora de 3 o 4 fps a más de 10.

También he cambiado los nodos que pasaban la información de la cámara a los rostopics. Estos publicaban demasiada información, lo que hacía que los fps de la imagen de profundidad no pasaran de 10, ya que también publicaban la imagen de color y realizaban muchas tareas que no iba a utilizar para mi objetivo. Por ello, simplemente me he quedado con la parte del código que me permite obtener la imagen de profundidad, lo que ha hecho que pase de 10 fps en el topic original de la imagen de profundidad de la cámara a 30 fps.

Finalmente, he corregido el sincronizador, ya que no estaba suscribiéndose a los topics correctos.

La tarea para el próximo día será publicar la información de las distintas imágenes de profundidad en un único PCL y también comprobar si así RViz es capaz de mostrar el pointcloud total correctamente, ya que varios pointclouds simultáneamente (uno por cámara) va con lag.

## 04/02/2025 

Hoy he intentado crear un nodo con el código del sincronizador para que, una vez tenga las imágenes de profundidad, publicar un único PCL, pero no me está terminando de funcionar. Tengo que revisar si es por el frame en el que estoy publicando, si es por las rotaciones que estoy haciendo o por qué es.

## 07/02/2025 
Hoy he conseguido tener los pointclouds en un único frame de forma correcta y que la cámara me publique imágenes de profundidad a 80 fps. También he intentado optimizar el PCL sincronizado, pero con 3 imágenes me va a menos de 5 fps. He intentado paralelizar, proyectar las 3 imágenes de profundidad usando un único `for` doble, etc., pero nada parece funcionar.

## 10/02/2025 

Hoy hemos probado a reducir la resolución de los pointclouds para ver si obteníamos una PCL sincronizada a una mayor frecuencia (partíamos de menos de 4 Hz). Hemos pasado de realizar la proyección 2D a 3D con las imágenes de profundidad por cada fila y columna a hacerlo cada 4 filas y columnas, y el resultado final ha sido una PCL sincronizada con las 3 cámaras a 55 Hz, es decir, una mejora de ×50.

Tras estos buenos resultados, hemos comprobado la viabilidad del proyecto y hemos decidido pasar a la fase de diseño 3D de nuestro sistema. Queremos comparar nuestro sistema con el anterior, que usaba un LiDAR, por lo que hemos decidido modificar el acople del sensor para que ahora tenga nuestro sistema de cámaras y poder realizar una comparación directa.

También he hecho unos primeros prototipos del soporte de la cámara con distintos ángulos entre las cámaras (145 y 160) para ver si las nubes de puntos consiguen solaparse y poder calibrar nuestro sistema. Esta será la tarea para mañana.

## 11/02/2025 

Hoy he añadido al Xacro del sistema el diseño 3D del prototipo y hecho unos primeros test con la configuración actual de las cámaras. El próximo día tocará terminar de corregir los pointclouds. Creo que se debe a que la rototraslación primero tiene en cuenta la rotación y luego la traslación, y por eso lo estoy haciendo mal.

También ahora los launchers buscan las cámaras específicas para cada nodo, algo importante ya que cada cámara de nuestro sistema tiene una posición específica.

![Screenshot from 2025-02-11 14-57-58](https://github.com/user-attachments/assets/1eb3f2e1-1fdc-42a8-92ee-875016247257)  
![Screenshot from 2025-02-11 14-57-49](https://github.com/user-attachments/assets/d2154dd6-0ed8-46ba-8fd9-2195ab528985)  
*(Añadir imagen .webp de la configuración del sistema y del modelo 3D del prototipo usando FreeCAD.)*

## 14/02/2025

Hoy he corregido la rototraslación de las cámaras para que el PCL resultante fuera correcto, y funciona:  
[tapando_camaras_mano.webm](https://github.com/user-attachments/assets/cb4d1d2b-1c9f-4ac8-806d-48cdeadc1641)  

Como hay, según parece, bastante solapamiento, voy a probar con el de 145 grados en lugar de 160.

He probado con 145 grados (un octógono en lugar de un decágono) y también hay solapamiento. Por ende, es mejor usar esta estructura en lugar de la anterior, ya que para cubrir los 360 grados, si quisiéramos, necesitaríamos 8 cámaras en lugar de 10.

El siguiente paso será hacer una estructura para acoplar las 8 cámaras y sustituir al LiDAR en la estructura del sistema de percepción inicial. Y también ver qué pasa con el URDF de las cámaras, que cuando llamo al `multicam`, me sale una RealSense "por la cara" y deja de aparecerme la estructura de mi sistema.

## 17/02/2025 

## 17/02/2025

Hoy he probado una estructura hexagonal en lugar de octogonal, como el día anterior, para ver si había solapamiento y usar 6 cámaras en lugar de 8. Esta estructura ha sustituido a la del LiDAR del sistema anterior, teniendo el siguiente resultado:  
![IMG_4177](https://github.com/user-attachments/assets/a8879ac3-e208-4fe7-a589-86c20d1c3e97)  
![IMG_4178](https://github.com/user-attachments/assets/7bfe2a8c-254a-4d73-9766-9c548469a637)

He visto que había solapamiento (voy tapando cámaras de forma secuencial —derecha, central, izquierda— para comprobar si solapan):  
[base_hexag.webm](https://github.com/user-attachments/assets/6d846c59-1725-49b3-9dd0-9d2ea55a5428)

Por lo tanto, he decidido probar a hacer un primer mapa con `lidarslam_ros2`. Con esta primera prueba he detectado que quizá la variabilidad con la que se publica el PCL sincronizado afecta a la construcción de mapas, ya que este paquete tiene un parámetro para indicar la frecuencia de publicación del scan (el topic de la PCL que se usa para construir el mapa), y con una frecuencia muy alta me ha salido un mapa malo, pero reduciéndola me ha salido un mapa bastante mejor:  
![Screenshot_from_2025-02-17_15-23-01](https://github.com/user-attachments/assets/c9bf900d-963c-43a7-b2a4-8b49842a924f)

Esta será la tarea del próximo día. Además, también he probado con MOLA, pero no me funcionaba tampoco. Me daba un error relacionado con `ODOM`.

## 19/02/2025 

## 19/02/2025

Hoy he probado a usar `wall_timers` para ver si `lidarslam_ros2` nos daba mejores resultados al publicar a una frecuencia constante, pero no. Vamos a optar por calibrar las cámaras con ICP primero y después probar a mapear. Esta será la tarea del próximo día.

## 21/02/2025 

Hoy he bajado la resolución de la nube de puntos para ver si así el mapa obtenido mejoraba, ya que intentar ver cómo se ha modificado el sistema basándose en la nube de puntos anterior y actual puede hacer que, con nubes de puntos muy grandes, se dificulte la localización y construcción de mapas.

Esta hipótesis ha resultado ser cierta, ya que hemos obtenido finalmente un mapa bastante bueno del laboratorio de robótica, teniendo en cuenta que aún no hemos calibrado nuestro sistema. Solo estamos teniendo en cuenta las posiciones relativas de las cámaras usando TFs basados en el diseño 3D.

Los siguientes pasos son:
- Crear una estructura que contenga tanto a las cámaras como al LiDAR.
- Calibrar el sistema de cámaras entre sí.
- Calibrar el sistema de cámaras con el LiDAR.
- Obtener resultados probando en distintos entornos.

## 24-02-2025 

Hoy he terminado los nuevos diseños 3D del sistema:
![Screenshot from 2025-02-27 14-18-56](https://github.com/user-attachments/assets/7539e05a-5e6c-4674-b8a0-f0f206de5b25)
![Screenshot from 2025-02-27 14-18-49](https://github.com/user-attachments/assets/c444168e-d124-4b16-a73c-d65a86d219c0)
![Screenshot from 2025-02-27 14-18-40](https://github.com/user-attachments/assets/f3728a95-40ec-4402-8235-f6fa26503233)

## 27-02-2025 

Hoy he terminado de imprimir las nuevas piezas del sistema y de comprobar que TODO se ajustara correctamente. Hay un fallo de diseño: falta un taladro adicional para que pase el cable del LiDAR sin ocluir ninguna cámara hasta conectar con la NUC. Esto tengo que corregirlo en el modelo 3D y realizaré este taladro de forma manual.

Para los próximos días tendré que:
- Actualizar los Xacro,
- Usar 5 cámaras,
- Calibrar el sistema completo,
- Y realizar los rosbags de los distintos escenarios.


## 03-03-2025 
Hoy he actualizado los `.xacros` del nuevo sistema de percepción: 
![Screenshot from 2025-03-03 16-12-34](https://github.com/user-attachments/assets/13aafd61-7ec6-4d9c-b9c2-36b1d8a29518)  
![Screenshot from 2025-03-03 16-11-40](https://github.com/user-attachments/assets/ef166777-5f98-4e35-bbac-11266e790939)   

## 04-03-2025 

Hoy he añadido 2 cámaras más al sistema, lo que nos ha reducido la frecuencia de la nube de puntos sincronizada de 50 Hz a 30 Hz, pero nos ha dado mucho más ángulo de visión.

También corregí un bug: si me dejaba de suscribir al topic de los `camera_info`, no se publicaba la PCL sincronizada, por lo que ya no me desuscribo.

**TODO:** revisar por qué ocurre esto.

## 05-03-2025 
Hoy he comenzado con el programa para calibrar las cámaras con ICP. También he tenido reunión con mi tutor sobre posibles temas de investigación y papers relacionados con mi TFM.

## 06-03-2025 
Hoy he terminado las calibraciones con ICP, tanto de las cámaras entre sí como de la nube de puntos final con la del LiDAR. Ya estamos listos para comenzar con las pruebas.

**TODO:**  
Anotar que, en las rototraslaciones de C1 a C4 y C5, se omitió la rotación real de las TFs. Se había puesto directamente una rotación en el eje Y que se conocía de antemano. Posteriormente, estas rotaciones fueron corregidas mediante ICP.

## 07-03-2025 

Hoy he conectado TODO el sistema correctamente para que funcione de manera autónoma y poder realizar las pruebas. Durante estas, hemos detectado que el pointcloud de la cámara deja de grabarse a partir de los 27 segundos de manera sistemática. Algo que no tiene sentido, ya que el LiDAR sigue grabándose.

La tarea del próximo día será revisar esto.

Sistema final resultante:  
![sistema_final2](https://github.com/user-attachments/assets/d19835b5-6103-4f62-9985-79e7f82ab9f7)  
![sistemea_final](https://github.com/user-attachments/assets/6f8d0e96-9ca4-4cec-b08a-bba08045d99e)

## 10-03-2025 

Hoy solucioné el problema que tenía al grabar los rosbags, donde no se guardaban los datos de las cámaras correctamente. Testeando, nos dimos cuenta de que dejaba de grabar cuando desconectaba el cable Ethernet con el que me estaba conectando al ordenador a través de SSH. Algo raro, pero se solucionó conectándome a la NUC por Wi-Fi. 

También fue extraño que me saltaran errores de TCP al desconectar el HDMI. Pero bueno. Gracias a esto, pude grabar un primer rosbag del laboratorio de robótica y construir los primeros mapas. El mapa de la izquierda es usando el sistema de cámaras estéreo, y el de la derecha es con el LiDAR.  
![Screenshot from 2025-03-10 12-59-57](https://github.com/user-attachments/assets/544ad600-a2ba-4a44-9e57-cfaf3b3b8b48)

Estos mapas se obtuvieron usando el paquete `lidarslam_ros2`. Para el de las cámaras, se tuvo que jugar bastante con los parámetros de este paquete, ya que no terminaba de salir bien. El parámetro que más afectaba era el de la frecuencia, por lo que, investigando, nos dimos cuenta de que los rosbags no se estaban grabando con una frecuencia de publicación constante. Por eso decidimos intentar publicar con `wall_timers` la PCL a una frecuencia determinada, pero no obtuvimos los resultados esperados.

El mapa anterior se hizo con los `wall_timers` (nunca se llegaba a una frecuencia constante pese a tenerlos, y solo se reducía la frecuencia de publicación).

## 12-03-2025 

Hoy he probado a construir un mapa de un entorno más grande (planta uno del laboratorio de robótica) sin usar los `wall_timers`. Actualmente, mi nube de puntos sincronizada publica a 50 Hz, pero cuando me ponía a construir mapas, me di cuenta de que caía a 10 Hz. Creemos que esto se debe a la alta carga computacional, por lo que tuvimos que volver a ajustar los parámetros de `lidarslam_ros2`.

En este primer mapa, vemos cómo el laboratorio de robótica sí se mapea bien, así como la zona central de la planta (el redondel), pero cuando pasa por los pasillos se pierde. Esto es algo con lo que no contábamos, pero que tiene mucho sentido, ya que estamos estimando la profundidad con las cámaras a partir de la disparidad del sistema estéreo, y los pasillos no presentan casi disparidad.

*(Añadir captura del segundo rosbag: primero solo robótica, y luego el recorrido total).*

Finalmente, probé a hacer un mapa solo del laboratorio de robótica sin `wall_timers` y volvimos a obtener un resultado bastante bueno.  
*(Añadir captura correspondiente).*

## 17-03-2025 

Hoy he tratado de cambiar los parámetros de la configuración estéreo para obtener mejores mapas.

Mapa antes de cambiar la configuración (LiDAR vs sistema de cámaras):  
![Screenshot from 2025-03-17 13-14-14](https://github.com/user-attachments/assets/716050f2-d28a-46e6-ac0e-d73eeefc2e43)

Mapa después de ajustar la configuración:  
![50](https://github.com/user-attachments/assets/e6aa0644-9daa-4837-9ed7-54a46f8c67c0)

Vemos una mejora muy considerable. Pese a seguir probando configuraciones, eso es lo mejor que he conseguido de momento. 

Lo último que quiero probar es el perfil **high density** que el fabricante recomienda para navegación:  
![Screenshot from 2025-03-17 16-13-51](https://github.com/user-attachments/assets/453934e9-6e28-4e5a-972d-d67051ae1469)

Esta será la tarea para el próximo día.

## 31-03-2025 

Hoy he probado a construir un mapa con la recomendación del fabricante de **high_density** y hemos conseguido la mejor construcción del mapa 3D hasta el momento. 

Con esto damos las pruebas por finalizadas, ya que hemos comprobado la viabilidad del diseño para construir mapas 3D con el sistema estéreo.

![Screenshot from 2025-03-31 12-39-51](https://github.com/user-attachments/assets/3df1c4c5-9c2e-48e5-b414-2031972fce95)

## 04-04-2025

Hoy he comenzado a analizar los resultados de los experimentos. Lo primero que he querido hacer ha sido intentar alinear los 2 mapas obtenidos con ICP para realizar una comparativa visual. Tras varios intentos con distintos parámetros, el mapa no convergía, por lo que pensé que podría tratarse del ruido o de que hubiera demasiados puntos para comparar. Por ello, eliminé outliers de ambos mapas (el del LiDAR y el de nuestro sistema) y, aunque tampoco ha convergido, hemos visto que ambos mapas son bastante buenos, aunque sí es verdad que el de la cámara es algo más ruidoso.

Podemos observar cómo son los mapas sin procesar outliers en las siguientes dos imágenes (img 1 = mapa_lidar; img 2 = mapa_cámara):  
![Screenshot from 2025-04-04 18-20-49](https://github.com/user-attachments/assets/370d8334-1d5f-47a2-b509-5233dcda2a67)  
![Screenshot from 2025-04-04 18-20-39](https://github.com/user-attachments/assets/37fa5ada-7bf0-440f-9552-3049e9c8b174)  

Es importante no considerar el techo como ruido, ya que el LiDAR lo sensa prácticamente para construir el mapa debido a la distribución de los planos en los que mide el sensor, mientras que la cámara sí lo observa casi TODO el tiempo.  

Y en las siguientes tres imágenes se puede observar el mapa del LiDAR, el mapa de la cámara y su superposición eliminando outliers, respectivamente:  
![Screenshot from 2025-04-04 18-08-45](https://github.com/user-attachments/assets/037812a9-1c11-4e0e-a5fc-f7a1e67c5623)  
![Screenshot from 2025-04-04 18-08-16](https://github.com/user-attachments/assets/92b6db45-e98c-4c01-b906-6b99d4ff7291)  
![Screenshot from 2025-04-04 18-08-30](https://github.com/user-attachments/assets/1bd98470-ef8b-4bfa-aa74-a89ff07d2c35)

## 07-04-2025 

Hoy he probado a realizar distintos filtros antes de publicar la nube de puntos:
- No publicar puntos a más de 10 metros (parece que funciona mejor).
- Filtrar outliers en cada iteración (demasiado costoso computacionalmente).
- Quitar 50 píxeles de la banda superior e inferior de la imagen para no captar tanto techo y suelo (no mejora los mapas).

También hemos obtenido las medidas reales del laboratorio para comparar con nuestro mapa y he grabado un vídeo de cómo se mapea simultáneamente con el LiDAR y la cámara.