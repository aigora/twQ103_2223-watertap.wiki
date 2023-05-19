
 
Al iniciar el programa, lo primero que pide es el nombre y el apellido para dirigirse al usuario. Te da una breve explicación de cómo funciona el programa y seguidamente te da opciones para que lo puedas poner en funcionamiento.    
  El objetivo de nuestro programa es tener a disposición de una manera sencilla todos los datos de las fuentes del barrio de Lavapiés. Desde el principio teníamos claro que queríamos hacer la media, mediana, comparaciones como el máximo, el mínimo, ordenar todos los datos e incluso que el usuario pueda introducir nuevos datos. Pero a medida que avanzábamos con este proyecto, se nos fueron ocurriendo ideas como analizar la dispersión o poder buscar datos concretos.      
![flujo diagrama](https://github.com/aigora/twQ103_2223-watertap/assets/130644552/633d0993-ac84-44e0-94f8-ec5c9f57c1ee)
    
 El programa gira en torno a un **menú principal** de opciones para analizar los datos de las fuentes del barrio de Lavapiés. Dicho menú consta de 8 opciones:     
**AÑADIR NUEVOS DATOS**:      
  En esta opción principalmente se puede elegir guardar los datos para poder utilizarlos en las siguientes opciones. Para poder manejar esos datos, se pide el año, el mes y ya los datos de pH, conductividad, turbidez y coliformes que quieres introducir. Si se decide almacenar los datos, se hace en un vector de estructuras.   

**BÚSQUEDA DE DATOS**:   
  Se puede llegar a buscar un dato tanto por su año, como por su mes, su pH, su turbidez... También te da la opción de buscar un dato específico o un intervalo.     

**DISPERSIÓN PH**:    
Se mide la dispersión del pH respecto a uno neutro. Se pide número de fuente, año y mes y así mide el grado de dispersión. También mide la acidez o basicidad del pH.    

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
Cambios entre meses:

**IMPRIMIR TODOS LOS DATOS POR PANTALLA**:   
  Se pueden imprimir tanto ordenados por fecha, en cualquier orden o por número de fuente. 
