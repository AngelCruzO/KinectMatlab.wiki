# calcularAngulo

Calcula el angulo entre dos vectores, obtenidos durante la adquisición de datos. Estos vectores se construyen entre dos articulaciones.

Entrada:
- v1: vector de 2 o 3 elementos.
- v2: vector de 2 o 3 elementos.

Salida:
- theta: angulo resultante entre v1 y v2. 

$$\theta = cos^{-1}(\frac{\vec{v1}\cdot\vec{v2}}{||\vec{v1}|| ||\vec{v2}||})$$

# graficarArticulaciones
Grafica las coordenadas (x,y) para una articulación, considerando los lados izquierdo y derecho.

Entrada:
- value: Cadena de texto, indicando el nombre de la articulación
- datos: coordenadas de la articulación obtenidas de la adquisición de datos.

# graficarEsqueleto

Muestra la representación grafica del esqueleto de un paciente, generado a traves de los puntos obtenidos de la adquisición.

Entrada:
- nBodies: numero de cuerpos captados.
- skeletonJoints: matriz que contiene las coordenadas para cada articulación.

# calcularCinematicaDirecta

Calcula la posición del marco de referencia para ambos pies, mediante ecuaciones obtenidas por cinematica directa.

Entrada:
- angulos: vector de angulos entre articulaciones.
- links: vector de eslabones entre articulaciones.

Salida:
- x,y: coordenadas del marco de referencia para el pie. 

$x = a_{1}sin(\theta_{1})-a_{2}cos(\theta_{1}+\theta_{2})+a_{3}sin(\theta_{1}+\theta_{2}+\theta_{3})$

$y = -a_{1}cos(\theta_{1})-a_{2}sin(\theta_{1}+\theta_{2})-a_{3}cos(\theta_{1}+\theta_{2}+\theta_{3})$

donde:

$a_{1}= angulos(1), a_{2}= angulos(2), a_{3}= angulos(3)$

$\theta_{1}= links(1), \theta_{2}= links(2), \theta_{3}= links(3)$
