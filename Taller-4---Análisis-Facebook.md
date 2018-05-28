# Conexión a Facebook 

## Conexión a Facebook 
Antes de conectarnos ntremos a una pagina que queramos analizar o esta de referencia https://www.facebook.com/RealMadrid/,  una vez allí volvamos a presionar Ctrl + U.
¿como ven los datos?
![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/fb1.png?raw=true)

### 1.	Cargar los datos con el conector de Facebook


### 2.	Escoja la pagina a analizar
Por ejemplo si queremos analizar a https://www.facebook.com/RealMadrid/ se utiliza el id RealMadrid y seleccionamos  POST  
 ![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/fb2.png?raw=true)

Si hay inconvenientes, es necesario modificar la consulta para que se agregue un limite de datos 
let
    Source = Facebook.Graph("https://graph.facebook.com/v2.8/nombre_pagina/posts?limit=100")
in
    Source

### 3. Ahora trabajaremos con la columna de tiempo
Se tiene este tipo de formato 2018-05-23T21:20:01+0000 , en donde la T separa a la fecha de la hora. 
* Dupliquemos dos veces la columna  
* Para obtener la fecha selecciona la columna a trabajar y la  opción de obtener los datos antes de la T, una vez finalizado esto convierta a tipo fecha la columna.

  ![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/fb3.png?raw=true)

* Para obtener la hora esta entre la T y el +, se hace la misma aplicación pero utilizando la opción de texto entre delimitadores, una vez finalizado convertir a tipo tiempo

  ![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/fb.3.1.png?raw=true)

 

### 4. Ahora se va a acceder a la información anidada
Se observa este tipo de datos
 ![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/fb4.png?raw=true) 
### 5.Se expande la columna de object_link, se selecciona el campo connections, 
  ![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/fb5.png?raw=true)
En esta etapa esta analizando y extrayendo los datos anidados. 
### 6. Se expande la columna de comments, y se da la opción de aggregate con el fin de que cuente el numero de mensajes y de Id
 ![](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/fb6.png?raw=true)

 
## Ahora su reto
1. Representación mayor numero de comentarios por post o likes
2. Total de comentarios/likes 
3. Top de mayor comentarios/likes y su descripción 
4. Numero de comentarios/likes por año
5. Las 3 publicaciones mas antiguas
6. Las 10 ultimas publicaciones
7. Dos análisis libres adicionales

***

Puede descargar el siguiente modelo de ejemplo con la información cargada de real madrid, compensar y powerbi

[Ejemplo modelo Facebook](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/ejemplo%20facebook.pbix?raw=true)
 


