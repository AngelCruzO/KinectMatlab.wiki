# Teoria

## Cinematica Directa

Consiste en determinar la posición y orientación del extremo final de un robot manipulador con respecto al sistema de referencia de su base, cuando se conocen los valores de cada articulación y sus parametros geométricos. Uno de los metodos para simular y resolver este problema es el método Denavit-Hartenberg.

# Método Denavit-Hartenberg

Este método matematico estable de manera sistemática un sistema de coordenadas de forma matricial, el cual esta representado por cuatro transformaciones básicas, que dan como resultado la transformación homogenea $A_{i}$ :

$$A_{i} =  Rot_{z,\theta_{i}}Trans_{z,d_{i}}Trans_{x,a{i}}Rot_{x,\alpha_{i}}$$

$$= \left( \begin{matrix}
Cos(\theta_{i}) & -Sen(\theta_{i})Cos(\alpha_{i}) & Sen(\theta_{i})Sen(\alpha_{i}) & a_{i}Cos(\theta_{i}) \\
Sen(\theta_{i}) & Cos(\theta_{i})Cos(\alpha_{i}) & -Cos(\theta_{i})Sen(\alpha_{i}) & a_{i}Sen(\theta_{i}) \\
0 & Sen(\alpha_{i}) & Cos(\alpha_{i}) & d_{i}\\
0 & 0 & 0 & 1
\end{matrix} \right)$$

Las cuatro tranformaciones son las siguientes:


|    **Nombre**   |                  **Descripción**                  |
|:-----------------:|:----------------------------------------------:|
| $Rot_{z,\theta_{i}}$        | rotación en el eje $z$ correspondiente al ángulo $\theta_{i}$  |
| $Trans_{z,d_{i}}$            | translación en el eje $z$ tomando el desplazamiento $d_{i}$|
| $Trans_{x,a{i}}$ | translación en el eje $x$ con respecto al tamaño $a_{i}$|
| $Rot_{x,\alpha_{i}}$   | rotación en el eje $x$ correspondiente al ángulo $\alpha_{i}$|

Tambien se tienen los cuatro parametros para construir el sistema del método Denavit-Hartenberg, los cuales son:

|    **Parametro**   |                  **Descripción**                  |
|:-----------------:|:----------------------------------------------:|
| $a_{i}$        | tamaño del eslabón  |
| $\alpha_{i}$            | giro del eslabón en el eje $x$ |
| $d_{i}$ | dezplasamiento del eslabón |
| $\theta_{i}$   | giro del eslabón en el eje $z$|

donde el subindice $i$ representa i-esimo elemento que compone el sistema. Por otra parte la matriz $A_{i}$ se divide en dos componentes: una matriz 3x3 para la rotación y un vector 3x1 para la translación, que ubican el marco de referencia de la ultima articulación conforme al marco de origen.

## Estructura de un robot manipulador

Para poder encontrar la solución al método Denavit-Hartenberg se tiene que la estructura mecánica de un robor manipulador se componen de un eslabón (segmento rigido) conectado atraves de dos puntos o articulaciones, lo que permite que el sistema se pueda mover y cambiar su configuración espacial (Figura ) 

## Algoritmo Denavit-Hartenberg

- Paso 1: etiquetar y ubicar los ejes $z$, para cada articulación
- Paso 2: establecer el marco de referencia base a lo largo del eje $z_{0}$, teniendo en cuenta que los ejes $x_{0}$ y $y_{0}$ deben formar un marco de referencia en el espacio

El algoritmo prosigue con la ejecución desde el paso 3 hasta el paso 5, llevando a cabo un ciclo que busca identificar las transformaciones homogéneas para valores de $i = 1,...,n-1$

- Paso 3: ubicar el origen del marco $o_{i}$, si $z_{i}$ se intersecta con $z_{i-1}$ ubicar $o_{i}$ en la intersección; pero si $z_{i}$ es paralelo a $z_{i-1}$ ubicar $o_{i}$ a lo largo del eje $z_{i}$ correspondiente
- Paso 4: establecer el eje $x_{i}$ a lo largo de la normal ente $z_{i-1}$ y $z_{i}$ conforme al $o_{i}$ o en la dirección normal al plano $z_{i-1}$ y $z_{i}$ si se intersectan
- Paso 5: establecer $y_{i}$ para completar un marco de referencia en el espacio, siguiendo la regla de la mano derecha

Una vez conseguido los marcos de referencia hasta $n-1$, el algoritmo sigue con:

- Paso 6: establecer el marco de referencia final $x_{n}y_{n}z_{n}$, aplicando la regla de la mano derecha es preferible establecerlo en el centro de la articulación final
- Paso 7: teniendo todos los marcos de referencia construir la tabla de parámetros Denavit-Hartenberg con los parámetros $a_{i}, \alpha_{i}, d_{i} y \theta_{i}$
- Paso 8: formar las tranformaciones homogéneas $A_{i}$ sustituyendo los datos obtenidos del paso anterior
- Paso 9: por ultimo, se realiza la construcción de $T^0_{n}$ como el producto punto de las tranformaciones homogéneas resultantes, $T^0_{n}$ = A_{1} \cdot A_{2} \cdot
A_{n-1} \cdot A_{n}$ obteniendo la orientación y posición del marco de referencia de la articulación final

# Modelo de cinematica directa para miembros inferiores (piernas)



