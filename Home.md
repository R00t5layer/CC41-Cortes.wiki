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
Para abarcar este ámbito del problema, y obtener resultados con mayor facilidad, se ha realizado una función en donde se inserte la lista de "rectángulos" leidos, en donde se  


