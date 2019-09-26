# Welcome to the CC41-Cortes wiki!

## Introducción
El empaquetado de piezas es un problema conocido para las industrias. También es conocido como strip-packing,  son una clase de problema de optimización, en donde se intenta juntar objetos de distintas formas en contenedores de una forma determinada. El objetivo es empacar todos esos objetos en un solo contenedor, o utilizando la menor cantidad de contenedores.

## Motivación
La motivación surge a la hora de saber que no existe un algoritmo óptimo y que sea adaptable para cualquier uso. Es entonces que se toma en cuenta el desarrollo de este proyecto, para desarrollar nuestra lógica, usar los temas llevados en clase y que sirva de punto de partida para su futura mejora.

## Objetivos del Proyecto
El principal objetivo es resolver la problemática, teniendo en cuenta los temas llevados a lo largo del curso, ver como se podría resolver, de que forma, y que métodos se usarán para que el algoritmo sea óptimo.
También encontrar una solución funcional al problema planteado.

## Estrategias Usadas
### 1) Procesamiento de datos
El procesamiento de datos se está desarrollando mediante Listas, se tiene conocimiento que las dos primeras lineas del archivo son Ancho, Alto y Cantidad de items a introducir, por este motivo las guardamos en una lista distinta cada uno.
A continuación, se sigue leyendo el archivo y a partir de la segunda linea se guardan en una lista el ID(la letra), el ancho,alto y cantidad a introducir, de cada plancha puesta en el archivo.
Al mismo tiempo se empezará a validar si es que la cantidad de planchas definida, coincide con las ingresadas, en caso no coincidan, se procederá a finalizar el proceso

![CAPTURA LECTURA](https://user-images.githubusercontent.com/30440872/65634458-dfdd5b00-dfa3-11e9-890d-c1a7399c1f07.PNG)



Luego procedemos a juntar los resultados obtenidos y retornarlos para empezar con el algoritmo que establece prioridades

![image](https://user-images.githubusercontent.com/30440872/65638201-35693600-dfab-11e9-8785-5b1908ca4363.png)

### 2) Establecer prioridad
Para abarcar este ámbito del problema, y obtener resultados con mayor facilidad, se ha realizado una función en donde se inserte la lista de "rectángulos" leidos, en donde se  priorice los rectángulos con mayor tamaño, de esta forma nos aseguramos que los más grandes sean dibujados primero, esta técnica es llamada "Establecer prioridades", junto con este método, se está usando "Corte de guillotina" esto consiste en, como bien dice su nombre, cortar como si fuera una guillotina. Explicando mejor la definición y resumirlo en pocas palabras, se trata de realizar con un solo corte en la plancha, la mayor de soluciones posibles y que el programa sea eficiente, por esta razón vemos si es que lo ponemos horizontal o vertical, según las especificaciones definidas en el archivo leido. Una vez ordenados, llevamos al siguiente paso y la solución central de este problema planteado.

![LECTURA ORDENAR](https://user-images.githubusercontent.com/30440872/65653703-cce67d00-dfdb-11e9-822b-6bbfe73162c7.PNG)


### 3) Backtracking
Ha sido la técnica escogida para desarrollar el problema, debido a la gran cantidad de posibilidades que existen, es la más eficiente ya que posee un espacio de búsqueda, que tiene cada estado de cada rectángulo que se lee.
#### Explicando el código
En primer lugar, todos empezarán con prioridad 6, que en este caso a mayor número menor prioridad de estar dibujado primero se tiene. En estas condicionales se compara literalmente en que orientación se van a dibujar, dependiendo claro, si es que en posición horizontal su ancho es mayor que el ancho de la placa, y en la segunda pasada si el ancho es mayor que la altura de la plancha, de igual forma con la altura. De esta forma se halla la orientación, su prioridad, y mejor. 
Orientación ---> Vertical u Horizontal
Prioridad ---> Indica su posición en la cola de prioridad( mayor número es menos prioridad)
Mejor ---> Indica que rectángulo es el que tiene mayor prioridad y depende de la orientación indica como se va a dibujar, sus coordenadas

Dependiendo de su prioridad, se procerderá a volver a reubicarlo para ejecutar de nuevo el backtracking, en un nuevo estado para poder encontrar su posición más eficiente.

Una vez encontrada una solución para ese rectángulo, se procede a agregarlo a una tupla de rectángulos, en donde se guarda su posición y coordenadas.

![backtracking](https://user-images.githubusercontent.com/30440872/65654663-361bbf80-dfdf-11e9-8fb4-b72cb9f99fc8.PNG)

## Análisis de Complejidad Algorítmica

## Conclusiones
Para el desarrollo de este proyecto se tuvo que pensar mucho en la forma de desarrollarlo, desde leer heurísticas hasta tener que buscar soluciones mucho más avanzadas, si bien es cierto, no existe solución 100% efectiva para este problema.
Para soluciones pequeñas no es tan dificil su solución, por lo que su el hardware en ese caso no es tan importante, sin embargo, para soluciones con mucho más datos, se necesita hardware muy potente, ya que se verán muchos más estados, también depende mucho de los datos ingresados. La ventaja de usar backtracking es que puedes ver cada estado que puede generar cada rectángulo y en cierta forma encontrarás una solución, y básicamente probarás cada combinación hasta encontrar la que resuelva el problema (usa brute force en muchos casos). Pero la desventaja significativa es esa misma, que se usan muchos recursos para probar todas las soluciones y encontrar una, se podría mejorar con Threads, ya que de esa forma sería un poco más rápida la tarea de buscar los lugares perfectos para posicionar los rectángulos.

