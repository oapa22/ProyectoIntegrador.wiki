# Proyecto Integrador

| **Integrantes**  | **Docente**     |
|------------------|-----------------|
| Jonathan Coronel | Manuel Valarezo |
| Orly Flores      | Jorge López     |
| Oliver Pinos     | Jorge López     |

## **Drescripción de los datos**

| **Nombre de columna** | **Tipo de dato** | **Propósito**                                                                | **Observaciones**                                                                                                                                                                        |
|-----------------------|------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| index                 | Int              | Almacenar un número el cual sirve para enumerar las filas en orden.         | Cuenta numérica que empieza desde el 0, nunca se repite y no puede ser nulo.                                                                                                   |
| budget                | Int              | Almacenar el presupuesto que se ha usado en la producción de la película.    | El presupuesto puede ser 0, pero no nulo.                                                                                                                                                |
| genres                | String           | Almacenar los géneros de la película.                                        | Se pueden almacenar 0 o más géneros, dichos géneros están separados por un espacio.                                                                                                      |
| homepage              | String [URL]     | Almacenar la página web de la película.                                      | Es una URL que nos lleva a una página web dentro del navegador, las películas no siempre cuentan con una página web.                                                                     |
| id                    | Int              | Almacenar un id perteneciente a la película.                                 | Es un número entero que no tiene un orden apreciable, dicho valor nunca se repite y no puede ser nulo.                                                                                   |
| keywords              | String           | Almacenar las palabras clave de la película                                  | Se pueden almacenar 0 o más palabras clave, las cuales están separadas por un espacio.                                                                                                   |
| original_language     | String           | Almacenar el idioma original de la película.                                 | El lenguaje esta almacenado con un formato en el cual se usan dos letras para diferenciarlo.                                                                                             |
| original_title        | String           | Almacenar el título original de la película.                                 | El título puede contener caracteres especiales, debido al idioma original de la película.                                                                                                |
| overwiew              | String           | Almacenar la sinopsis de la película.                                        | Todas las películas deberían de tener una sinopsis, sin embargo, hay películas que no cuentan con una.                                                                                   |
| popularity            | Double           | Almacenar la popularidad de la película.                                     | Al parecer, la popularidad va desde el 0 hasta el 100, sin embargo, hay un error en un valor en el cual se coloco la coma de forma errónea, lo cual hace que sobrepase el límite de 100. |
| production_companies  | JSON             | Almacenar las compañías que han participado en la producción de la película. | Esta columna se encuentra en formato JSON, en ellas se almacena el nombre y el id de la o las compañías, hay películas las cuales no cuentan con compañías participantes.                |
| production_countries  | JSON             | Almacenar los países en los cuales se ha producido la película.              | Se almacena el nombre del país y su respectivo formato iso_3166_1, hay películas las cuales no tienen ningún país asociado.                                                              |
| release_date          | Date             | Almacenar la fecha de salida de la película.                                 | Aunque hayan películas las cuales solo tienen un estado de rumoreadas, de igual forma cuentan con una fecha de salida.                                                                   |
| revenue               | Int              | Almacenar las ganancias de la película.                                      | Hay películas las cuales cuentan con una ganancia de 0, además, el valor de las ganancias casi siempre será de tipo decimal, sin embargo, en esta tabla se ha almacenado en tipo entero. |
| runtime               | Double           | Almacenar la duración de la película.                                        | La duración esta almacenada en minutos, sin embargo, siempre se incluye un 0 al final despues de la coma, además, hay películas las cuales tienen una duración de 0.                      |
| spoken_languages      | JSON             | Almacenar los idiomas hablados en la película.                               | Se almacena el nombre del idioma y su respectivo formato iso_639_1, existen películas las cuales tienen ningún idioma hablado.                                                           |
| status                | String           | Almacenar el estado de la película.                                          | La gran mayoría de las películas tienen el estado de "Released", sin embargo, hay películas con estados diferentes, como por ejemplo, "Rumored".                                         |
| tagline               | String           | Almacenar el eslogan de la película.                                         | No todas las películas cuentan con un eslogan.                                                                                                                                           |
| title                 | String           | Almacenar la traducción del título original de la película al inglés.        | Si la película ya contaba con un título en inglés, este no se traduce y se usa su título original.                                                                                       |
| vote_average          | Double           | Almacenar la puntuación de la película.                                      | La puntuación va desde el número 0 hasta el número 10.                                                                                                                                   |
| vote_count            | Int              | Almacenar la cantidad de votos que obtuvo la película.                       | Estos votos son los que generaron la puntuación de la película, puede haber 0 o más votos.                                                                                               |
| cast                  | String           | Almacenar los actores de la película.                                        | Se pueden almacenar 0 o más actores, los cuales están separados por un espacio.                                                                                                          |
| crew                  | JSON             | Almacenar las personas encargadas en la producción de la película.           | Se almacena el nombre, género, departamento, trabajo, credit_id y su id de cada persona que haya participado en la producción de la película.                                            |
| director              | String           | Almacenar el director de la película.                                        | Hay películas las cuales no cuentan con un director.                                                                                                                                     |

## **Lectura del CSV**
En Scala contamos con librerías que nos facilitan mucho la tarea de leer un csv desde el lenguaje de programación. Para realizar la lectura del CSV movie_dataset se ha utilizado la librería "scala-csv" y la librería ya integrada "File". Para poder importar la librería “scala-csv” debemos de crear un proyecto Scala sbt, en el archivo que se crea automáticamente de nombre build.sbt debemos de incluir la sentencia que se muestra a continuación.
```Scala
libraryDependencies += "com.github.tototoshi" %% "scala-csv" % "1.3.10"
```
Una vez insertada la librería pasaremos a importarla a nuestro proyecto, para ello creamos un nuevo objeto Scala que nos servirá como Main, en dicho objeto debemos importar las dos librerías mencionadas anteriormente, tal como se ve en las siguientes líneas de código.
```Scala
import com.github.tototoshi.csv._
import java.io.File
```
Gracias a la importación de estas dos librerías se ha podido leer el archivo CSV. Luego de esto, lo que se ha hecho es usar la sentencia CSVReader y abrir el archivo usando File, luego de esto se ha podido guardar la data que hemos leído del CSV en una variable a la cual se deberá especificar que también tiene que almacenar los títulos de las columnas, y para finalizar, la variable anterior se ha guardado en otra variable la cual usaremos para realizar los análisis exploratorios. El código para realizar lo mencionado anteriormente se muestra a continuación.
```Scala
val reader = CSVReader.open(new File("C:\\Users\\user\\IdeaProjects\\Avance1\\movie_dataset.csv"))
val data = reader.allWithHeaders()
reader.close()
```
Debemos de recordar que siempre tenemos que cerrar la variable que usamos para abrir el archivo csv. Una vez acabado todos estos pasos, ya podremos hacer los trabajos de limpieza y población, ya que el csv se encuentra dentro de la variable que hemos creado la cual tiene de nombre data.

Para poder trabajar con los datos tipo JSON deberemos de importar una librería más, en nuestro caso se ha usado la librería “play-json”, ya que se nos hace muy intuitiva y sencilla de usar, a continuación, se mostrarán las sentencias necesarias para poder importar dicha librería.
```Scala
libraryDependencies += "com.typesafe.play" %% "play-json" % "2.9.3"
```
```Scala
import play.api.libs.json._
import play.api.libs.json.{JsArray, JsValue, Json}
```
## **Análisis exploratorio**
Para realizar los análisis exploratorios se han divido las columnas del CSV en tres secciones: Columnas numéricas, Columnas de texto y Columnas JSON, esto se ha hecho porque las 3 columnas se deben trabajar de forma distinta.

Para las Columnas numéricas, se han hecho estadísticas básicas, las cuales son el mayor, menor y el promedio de los valores numéricos, sin embargo, para muchas de estas columnas las filas que contengan valores "0" no son relevantes en las estadísticas, entonces, se ha omitido dicho valor y se han hecho las estadísticas sin tener en cuenta el valor "0". Se han omitido las columnas "id" e "index", ya que, aunque son datos numéricos, dichos datos actúan como un identificador, y no un valor que tenga que ser analizado para realizar las estadísticas básicas.

Para las Columnas de texto, se han hecho distribuciones de frecuencia, en donde especificamos el datos que más o menos se repitan entre las distintas películas.

Para las Columnas JSON, se ha tenido que realizar una investigación aparte sobre como manejar el formato JSON y buscar una librería que nos ayude a realizar este trabajo, entonces, se ha decidido trabajar con la librería "play-json", la cual nos ayudará a convertir una cadena de texto en un dato tipo JSON, para así poder manejar los datos que contiene el JSON de forma individual, para este caso, aunque hayan datos dentro del JSON los cuales son numéricos, son solo un identificador, y se deben de omitir a la hora de realizar las estadísticas básicas, entonces, se deberán manejar los datos del JSON de igual forma que se ha hecho con las Columnas de texto, es decir, se deben de realizar las distribuciones de frecuencia.

Para realizar los gráficos se ha usado la librería "evilplot", dicha librería nos da la opción de hacer distintos tipos de gráficos, como un gráfico de barras o gráficos de pastel. Para la mayoría de las columnas, se ha decidido realizar los gráficos en base a un top 10 de mayores y menores apariciones de los datos dentro de las películas, los cuales se muestran a continuación:

## **Limpieza**
Dentro del CSV existen dos columnas las cuales tienen que ser limpiadas, las cuales son "cast" y "crew". En el caso de la columna "cast", el problema que tiene es que los nombres de los actores no tienen un separador en específico, sino que están separados por un espacio, entonces, si usamos el espacio como un separador, se separarán el nombre de los apellidos de los actores, además, hay actores los cuales tienen solo un nombre, o también, actores que contengan más de tres nombres. Para solucionar este problema se ha usado el servicio de "MeaningCloud", el cual nos permite mandar la cadena de texto con los nombres de los actores y el servicio separará los actores. Para esto se deberá importar la librería "requests", perteneciente al servicio de "MeaningCloud". Para utilizar el servicio dentro de nuestro proyecto se ha creado una función la cual permite separar el nombre de los actores, en dicha función se necesita nuestra API KEY, la cual la podremos obtener desde la página de "MeaningCloud", luego, se llama a la función haciendo un mapeo con las filas de cada una de las películas. Como resultado obtendremos una lista de los nombres de los actores y la id de la película en donde actúan.

En el caso de la columna "crew", el problema es que el JSON tiene un formato el cual no es válido para el lenguaje Scala, entonces, da error a la hora de convertirlo a tipo JSON usando la librería "play-json", se esta usando una comilla simple (') en vez de comilla doble (") para delimitar los campos. A simple vista, el problema se arregla reemplazando la comilla simple por una comilla doble, sin embargo, existen tres casos en los cuales esta solución no funciona.
En el primer caso, cuando el nombre de la persona lleva una comilla simple, a la hora de realizar el reemplazo, el dato queda con una comilla doble en medio del nombre, la cual delimita el final del dato, cuando ese no es el verdadero final.
## **Trabajo con base de datos**