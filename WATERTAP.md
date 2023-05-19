
 
Al iniciar el programa, lo primero que pide es el nombre y el apellido para dirigirse al usuario. Te da una breve explicación de cómo funciona el programa y seguidamente te da opciones para que lo puedas poner en funcionamiento.    
  El objetivo de nuestro programa es tener a disposición de una manera sencilla todos los datos de las fuentes del barrio de Lavapiés. Desde el principio teníamos claro que queríamos hacer la media, mediana, comparaciones como el máximo, el mínimo, ordenar todos los datos e incluso que el usuario pueda introducir nuevos datos. Pero a medida que avanzábamos con este proyecto, se nos fueron ocurriendo ideas como analizar la dispersión o poder buscar datos concretos, pensando en como hacer de el programa lo más útil posible para la persona que necesite analizar los datos, además, para que fuese más estético, implementamos la posibilidad de usar ñ y tildes, y tratamos de centrar el menú principal.      
![flujo diagrama](https://github.com/aigora/twQ103_2223-watertap/assets/130644552/633d0993-ac84-44e0-94f8-ec5c9f57c1ee)

Lo primero que hace el programa al iniciarse es leer el fichero en el que estan escritos los datos dados en un principio y almacenar todos los datos en un vector de estructuras (un vector de fuentes); el primer dato del fichero será el número de datos que deberá leer, y luego empezará a leer fuente por fuente cada dato (número, ph, conductividad...), cada fuente sera una estructrura, compuesta por sus datos de ph, conductividad, turbidez, coliformes, el numero de fuente, mes, y año en el que los datos fueron recogidos, y dos variables nuevas: una llamada "esVolatil", bulleano que establecerá si las nuevas fuentes introducidas se guardarán para la próxima vez que el programa sea abierto (para los datos siendo leidos en el fichero será 0, puesto que no queremos que se borren si cuando el programa acabe), y por otro lado la variable "incluido", bulleano que será usado más adelante. Además, implementamos una funcion llamada "miscanf" que usamos durante todo el programa al pedir datos al usuario, para que en caso de que el usuario introduzca algo que no son números, un float en vez de un int, o ponga los decimales en vez de con puntos con comas, el programa le pida de nuevo los datos y no de errores (también, en la mayoría de datos pedidos al usuario, serán pedidos dentro de un dowhile, por si el usuario introduce un dato incorrecto).
 
 El programa gira en torno a un **menú principal** de opciones para analizar los datos de las fuentes del barrio de Lavapiés. Dicho menú consta de 9 opciones:    
 
**AÑADIR NUEVOS DATOS**:      
  En esta opción se puede elegir guardar los datos para poder utilizarlos en las siguientes opciones. Se puede elegir entre si guardar los datos para la próxima vez que el programa sea abierto, o si usarlos solo para esta vez. El programa preguntará cuantas fuentes nuevas introducirá, y los parámetros medidas de estas (además de en qué mes y año fueron recogidos los datos). El programa además creará un nuevo fichero donde se imprimirán solo los nuevos datos introducidos, si se introducen datos nuevos mas de una vez, el nombre del fichero irá cambiando para que no sea reescrito. Si se decide almacenar los datos para la próxima vez, se imprimirán todos los datos (incluso los no añadidos nuevos) en el fichero del principio del programa, actualizando el primer numero (numero de fuentes total=datos a leer), para que la próxima vez que el programa sea abierto y lea este fichero, contenga todos los datos.   

**BÚSQUEDA DE DATOS**:   
  Se puede llegar a buscar un dato tanto por su año, como por su mes, su pH, su turbidez... También te da la opción de buscar un dato específico o un intervalo. Si el programa encuentra un dato buscado, imprimira por pantalla la fuente de dicho dato, junto con todos sus parámetros, y cuantos datos han sido encontrados, al terminar la busqueda se le da al usuario la opción de realizar una búsqueda de la ya hecha (usando la variable de incluido, siendo 1 si un dato ha sido encontrado, y trabajando solo por tanto con los datos que están con un incluido=1), antes de hacer la primera búsqueda, debemos por tanto resetear la variable incluido de todas las fuentes a 1, con la función "reset".     

**DISPERSIÓN PH**:    
Se mide la dispersión del pH respecto a uno neutro. Se pide número de fuente, año y mes y si el programa encuentra una en su base de datos, mide el grado de dispersión con respecto a un ph neutro (7), midiendo así la acidez o basicidad del pH.    

**ESTADÍSTICAS**:     
     
En esta opción, se puede obtener la _media_ tanto del pH, como de la conductividad, turbidez y coliformes. Hemos pensado que sería buena idea que se pueda hacer la media de todas las fuentes, o de fuentes seleccionadas por el usuario o de un intervalo.    
     
<img width="395" alt="media2" src="https://github.com/aigora/twQ103_2223-watertap/assets/130644552/0fe8bd12-0f14-44f2-88c8-b71024d20036">

La _mediana_ también es posible obtenerla ya que el programa ordena los datos de menor a mayor y dependiendo si es par o impar, coge el valor intermedio o hace la media entre los datos que se acerquen más al punto intermedio.         
<img width="510" alt="mediana" src="https://github.com/aigora/twQ103_2223-watertap/assets/130644552/3d590840-8504-4c0c-aa2a-249f9c77dc74">

**COMPRACIÓN**:      
Se da a elegir de que dato quieres mostrar su máximo, mínimo, comparar entre fuentes dicho dato o imprimir por pantalla los datos ordenados de las dos formas posibles.       
<img width="563" alt="comparacion" src="https://github.com/aigora/twQ103_2223-watertap/assets/130644552/573f3897-9494-4191-9d17-e4e1c174527b">

**PRONÓSTICOS**: 
  Consiste en que en función de un dato pueda predecir. Se pide el dato del que quieres la predicción y en función de que otro dato quieres predecirlo.   
Se imprime por pantalla si la correlación es significativa y el porcentaje aproximado de fiabilidad, a parte del resultado esperado.   

**IMPRIMIR TODOS LOS DATOS POR PANTALLA**:   
  Se pueden imprimir tanto ordenados por fecha, en cualquier orden o por número de fuente. 

**CAMBIOS ENTRE MESES**
  En esta opción, comparará cuanto ha cambiado el ph, conductividad, turbidez o coliformes de un mes a otro (ya sea de una sola fuente o de la media de todas las fuentes).

**SALIR DEL PROGRAMA**
  El programa dará las gracias y se finalizará.