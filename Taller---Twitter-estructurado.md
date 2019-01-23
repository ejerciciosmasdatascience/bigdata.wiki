#  ANALISIS DE SU  TWITTER
## **Objetivo del taller :** conexión con información semiestructuada

### 1.Cree una cuenta de twitter o accese a la suya

### 2.Exportar sus estadísticas de Twitter desde http://analytics.twitter.com/.
![](https://raw.githubusercontent.com/ejerciciosmasdatascience/bigdata/master/tw1.png)

![](https://raw.githubusercontent.com/ejerciciosmasdatascience/bigdata/master/tw2.png)
 
### 3.Exportar resultados  , se obtiene un archivo .csv y se ve asi

![](https://raw.githubusercontent.com/ejerciciosmasdatascience/bigdata/master/tw3.png)
 
Si no tiene twitter puede descargar una muestra desde aqui : 
> [Datos de Muestra 1](https://github.com/ejerciciosmasdatascience/bigdata/blob/master/tweets.zip?raw=true)
> [Datos de Muestra 2](https://github.com/masdatascience/R/blob/master/tweets_2.zip?raw=true)
### 4.Impotar resultados como un Text/ CSV en Power BI
 
### 5.Enfoquemonos solamente en las coilumnas interesantes para nuestro análisis como son:
* Tweet texto
* Tiempo
* impresiones
* participación / engagements
* tasa de participación / engagement rate
* retweets
* respuestas / replies
* Les Gusta / likes
* clics en el perfil del usuario / user profile clicks
* clics de URL / url clicks
* clics de hashtag / hashtag clicks
* el detalle se expande / detail expands
### 6.	Creamos unos campos calculados para poder tener claro en que día y hora se hicieron estos twitts
* DiaSemana: Se duplica la columna de tiempo , se cambia tipo Date
* HoraDia: Se duplica la columna de tiempo, se cambia a tipo Time
* DiayHoraPost: Se duplica la columna de tiempo, se cambia a tipo Date/Time
7. Se carga los datos 

***

## **Su reto:** 
### Crear un Dashboard con difernetes contadores, que contenga por lo minimo los siguientes objetos de visualziación.
1. Cantidad  de tweets
2. Cantidad  de likes
3. Cantidad  de impresiones
4. Cantidad  de personas que han visto el perfil
5. Cantidad  de clicks
6. Cantidad de respuestas
7. Gráfica que muestra la cantidad de impresiones que se hacen en los días de la semana
8. Gráfica que muestra la cantidad de impresiones que se hacen en que horas del dia 
9. Visualizar los top 5  más impresos con el texto que tiene
10. Visualizar el tipo 5 con más links
