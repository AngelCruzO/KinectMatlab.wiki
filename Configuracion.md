# Propiedades

|    **Propiedad**   |         **Valor**         |                                            **Descripción**                                            |
|:------------------:|:-------------------------:|:-----------------------------------------------------------------------------------------------------:|
| Valor1             | 0                         | Valor entero para la primera perilla de la intensidad de color.                                       |
| Valor2             | 4096                      | Valor entero para la segunda perilla de intensidad de color.                                          |
| colors             | ['r';'g';'b';'c';'y';'m'] | Matriz de caracteres con las letras que corresponden a colores para la representación de esqueletos. |
| SkeletonConnection | [0-24]                    | Arreglo de arreglos que corresponden a cada vector que conforma un segmento del cuerpo.               |

# Matriz de conexiones de articulaciones

|    **Segmento**   |                  **Vectores**                  |
|:-----------------:|:----------------------------------------------:|
| Cabeza            | [3 21]                                         |
| Cuello            | [4 3]                                          |
| Columna vertebral | [21 5] [5 6]                                   |
| Brazo izquierdo   | [6 7] [7 8] [8 22] [8 23] [1 17] [17 18]       |
| Brazo derecho     | [18 19] [19 20] [1 13] [13 14] [14 15] [15 16] |
| Cadera            | [9 10] [10 11]                                 |
| Pierna izquierda  | [11 12] [12 24] [12 25]                        |
| Pierna derecha    | [21 2] [2 1] [21 9]                            |

# Variables de inicio

|      **Propiedad**     |      **Valor**     |                                              **Descripción**                                             |
|:----------------------:|:------------------:|:--------------------------------------------------------------------------------------------------------:|
| app.knbInf.Value       | app.Valor1         | Se asigna el valor de la propiedad Valor1 a la primera perilla                                           |
| app.knbSup.Value       | app.Valor2         | Se asigna el valor de la propiedad Valor2 a la segunda perilla.                                          |
| app.Lamp.Color         | [0.64,0.88,0.18]   | Arreglo de números flotantes que tienen el valor del color rojo, para encender la luz de funcionamiento. |
| app.tblDatos.Data      | zeros([3 1])       | Matriz de 3x1 inicializada en ceros, para la tabla de datos espacio temporales.                          |
| app.tblAngulos.Data    | zeros([3 2])       | Matriz de 3x2 inicializada en ceros, para la tabla de ángulos.                                           |
| app.tblLinks.Data      | zeros([3 2])       | Matriz de 3x2 inicializada en ceros, para la tabla de eslabones.                                         |
| app.axsPosicion.YLim   | [0 380]            | Arreglo para limitar el eje y del objeto Posicion, que va  desde 0 a 380 píxeles.                        |
| app.axsPosicion.XLim   | [0 512]            | Arreglo para limitar el eje x del objeto Posicion, que va desde 0 a 512 píxeles.                         |
| app.axsPuntos.YLim     | [0 380]            | Arreglo para limitar el eje y del objeto Puntos, que va desde 0 a 380 píxeles.                           |
| app.axsPuntos.XLim     | [0 512]            | Arreglo para limitar el eje x del objeto Puntos, que va desde 0 a 512 píxeles.                           |
| app.txtaMensajes.Value | "Iniciar Programa" | Cadena de caracteres asignada a la caja de texto Mensajes.                                               |

# Errores comunes

|            **Error**            |                              **Mensaje**                              |
|:-------------------------------:|:---------------------------------------------------------------------:|
| imaq:Kinect:createDepthInstance | No es posible crear un objeto de video, por favor  apague el programa |
| imaq:videoinput:noDevices       | El dispositivo Kinect no se encuentra conectado.                      |
| MATLAB:nonExistentField         | El seguimiento del cuerpo, no se puede realizar.                      |
| imaq:getdata:notRunning         | No se puede mostrar video o no hay frames  disponibles                |
| imaq:getdata:invalidOBJ         | Se ha eliminado el video, programa finalizado.                        |
| imaq:getdata:timeout            | El tiempo de espera está agotado.                                     |
| Cualquier otro caso             | Hay un error de ejecución, reiniciar el programa.                     |