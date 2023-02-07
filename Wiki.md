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
Se han definido distintos tipos de limpieza que se realizarán. En primer lugar, tenemos a las columnas numéricas y de texto, uno de los problemas encontradas con estas columnas es que hay datos vacíos, y a la hora de hacer análisis descriptivos ese dato vacío nos lanzará una excepción. Para arreglar este problema, debemos de aplicar un filter, el cual omitirá los datos que estén vacíos, como se muestra a continuación.
```Scala
data.flatMap(x => x.get("runtime")).filter(x => x.nonEmpty)
```
Además de esto, en la columna director existen nombres los cuales tienen caracteres unicode que reemplazan caracteres especiales, como las tildes o la letra "ñ". Un ejemplo de este problema se encuentra en el nombre Alejandro Gonz\u00e1lez I\u00f1\u00e1rritu, este nombre si estuviera bien formateado lo leeríamos como Alejandro González Iñárritu. Para solucionar este problema, debemos de hacer uso del método processEscapes, el cual se encuentra dentro de la clase StringContext, el código a usar se muestra a continuación.
```Scala
  val preDirectorData = data
    .flatMap(x => x.get("director"))
    .filter(_.nonEmpty)
    .map(StringContext.processEscapes)
    .distinct
    .sorted
```
Sin embargo, existen cadenas de tipo texto que no tiene un separador en específico, es decir, sus datos no están separados por una coma y no se sabe cuando es el final o el inició del siguiente dato. Esto ocurre con las columnas genre y cast.
En el caso de la columna genre, como primer paso debemos usar el filter anterior para omitir las filas con datos vacíos, el paso siguiente es buscar en dicha columna cuales son los datos que deberían de ir juntos, en este caso, nos encontramos con “Science Fiction” y “TV Movie”, si no hicieramos la limpieza, estos datos se contarían por separado, cuando claramente tienen que ir juntos. Para solucionar esto, se ha usado la función replace, la cual nos permite encontrar los datos descritos anteriormente, para luego poder reemplazarlos por el mismo dato pero incluimos un guión en medio de las dos palabras, esto con el propósito de que el dato se tome como uno solo. Seguido de esto, debemos de separar todos los datos entre sí, para ello se ha usado la función split, lo que hace esta función es separar los datos que se encuentran dentro de una lista, para ello debemos de definirle el separador que se usará, en nuestro caso, genre está separado solo por espacios, por esta razón es que se le ha explicado a la función que separe los datos usando el espacio como separador. Gracias a dicha función ya tenemos todos los datos separados. Como resultado, el cual se muestra en la siguiente sentencia de código, tenemos una variable la cual almacena todos los tipos de géneros distintos que puede adquirir una película.
```Scala
val preGenreData = data
.flatMap(x => x.get("genres"))
.filter(_.nonEmpty)
.map(x => x.replace("Science Fiction", "Science-Fiction"))
.map(x => x.replace("TV Movie", "TV-Movie"))
.flatMap(x => x.split(" "))
.distinct
.sorted
```
Ahora es el turno de la columna cast, esta columna almacena los nombres de los actores que han participado en la película, el problema con ella es que, de igual forma que con la columna genre, no tiene un separador en específico, sus datos están solo separados por un espacio y no se sabe el inicio y final de cada dato. 
En este caso la solución se complicó un poco. Para poder solucionar este problema, se ha tenido que recurrir a un servicio externo de nombre MeaningCloud, lo que haremos en este servicio es consultar cada fila de la columna cast, y, con ayuda de la inteligencia artificial, separaremos los nombres de cada actor mediante una coma. El primer paso es importar la librería del servicio, tal como se muestra a continuación.
```Scala
libraryDependencies += "com.lihaoyi" %% "requests" % "0.8.0"
```
```Scala
import requests.Response
```
Una vez importada la librería podemos empezar a trabajar con el servicio MeaningCloud, para ello usaremos una sentencia de código la cual, con cada fila de la columna que mandemos al servicio, nos devolverá una nueva lista, la misma fila mandada anteriormente con la diferencia de que dicha fila si está separada por comas. El código a usar se encuentra a continuación, donde habrá que rellenar el apartado “key” con la con la API-KEY que se genera al crearse una cuenta de MeaningCloud.
```Scala
  def actorsNames(dataRaw: String): Option[String] = {
    val response: Response = requests
      .post("http://api.meaningcloud.com/topics-2.0",
        data = Map("key" -> "TU API-KEY",
          "lang" -> "en",
          "txt" -> dataRaw,
          "tt" -> "e"),
        headers = Map("content-type" -> "application/x-www-form-urlencoded"))
    Thread.sleep(550)
    if(response.statusCode == 200) {
      Option(response.text)
    } else
      Option.empty
  }
```
Luego de esto pasaremos a la limpieza de la columna cast, para lograr esto usaremos el código mostrado a continuación.
```Scala
  val cast = data
    .map(row => row("cast"))
    .filter(_.nonEmpty)
    .map(StringContext.processEscapes)
    .map(actorsNames)
    .map(json => Try(Json.parse(json.get)))
    .filter(_.isSuccess)
    .map(_.get)
    .flatMap(json => json("entity_list").as[JsArray].value)
    .map(_("form"))
    .map(data => data.as[String])
    .toSet
```
Lo que se hace en el código es guardar todas las filas de la columna cast en una variable, luego, llamaremos al servicio MeaningCloud para que nos separé todos los nombres de los actores por comas, una vez hecho esto, filtraremos todos los datos que hayan sido validados correctamente, para luego quitar los nombres repetidos usando la sentencia .toSet. En resumen, gracias al código anterior, hemos guardado todos los nombres de los actores en una sola variable.

Por último, tenemos a las columnas tipo JSON, en específico a la columna crew. El problema con esta columna es que usa un formato el cual es válido solo para JavaScript. Normalmente, el delimitador de un JSON es la comilla doble, sin embargo, la columna crew tiene como delimitador comillas simples. Además de esto, la solución a este problema no es simplemente reemplazar todas las comillas simples por comillas dobles, esto es porque, dentro de crew existen nombres los cuales llevan comillas simples y comillas dobles en sus nombres, y, a la hora de hacer el reemplazo entre las comillas, habrán filas las cuales no quedarán como un JSON válido. Para arreglar este problema se han definido tres patrones que se repiten entre estas filas conflictivas.

Como primer patrón tenemos los nombres como “Mónica O’Brien”, como se puede observar, su nombre lleva una comilla simple, y si la reemplazamos por comilla doble, el nombre se convertiría en “Monica O”Brien”. Ahora tenemos una comilla doble que marca el final del delimitador a la derecha de la letra O, y fuera de este tenemos otro delimitador del final. Esto provoca que el JSON pase a ser un JSON no válido.

Como segundo y tercer patrón tenemos los nombres que llevan comillas dobles dentro de ellos, en el segundo patrón se encuentran aquellos nombres que llevan dichas comillas dobles a la mitad de su nombre, como, por ejemplo, “Mark “Tubby” Taylor”, y como tercer patrón tenemos los nombres que llevan comillas dobles al inicio de su nombre, como, por ejemplo, ““Weird Al” Yankovic”. Como se mencionó anteriormente, esto provoca que el final del JSON este en un sitio donde no debería de estar, y como resultado nos provoca que El JSON pase a ser un JSON no válido.

Para solucionar este problema se han definido tres funciones, una para cada patrón, las cuales nos ayudarán a reemplazar estos caracteres por caracteres de escape, los caracteres de escape nos ayudarán a escribir comillas dobles y comillas simples en un formato distinto, para que a la hora de reemplazar estos valores no ocurran los errores mencionares anteriormente. A continuación, se mostrarán las funciones las cuales nos harán este proceso.
```Scala
  def replacePattern1(original : String) : String = {
    var txtOr = original
    val pattern: Regex = "(\\s\"(.*?)\",)".r

    for(m <- pattern.findAllIn(original)) {
      val textOriginal = m
      val replacementText = m.replace("'", "-u0027")
      txtOr = txtOr.replace(textOriginal, replacementText)
    }
    txtOr
  }
```
```Scala
  def replacePattern2(original : String) : String = {
    var txtOr = original
    val pattern: Regex = "([a-z]\\s\"(.*?)\"\\s*[A-Z])".r
    for(m <- pattern.findAllIn(original)) {
      val textOriginal = m
      val replacementText = m.replace("\"", "-u0022")
      txtOr = txtOr.replace(textOriginal, replacementText)
    }
    txtOr
  }
```
```Scala
  def replacePattern3(original : String) : String = {
    var txtOr = original
    val pattern: Regex = "(:\\s'\"(.*?)',)".r
    for(m <- pattern.findAllIn(original)) {
      val textOriginal = m
      val replacementText = m.replace("\"", "-u0022")
      txtOr = txtOr.replace(textOriginal, replacementText)
    }
    txtOr
  }
```
Luego de tener listas las funciones procederemos a la limpieza de la columna crew, esto lo lograremos con la siguiente línea de código.
```Scala
  val crew = data
    .map(row => row("crew"))
    .map(replacePattern2)
    .map(replacePattern)
    .map(replacePattern3)
    .map(text => text.replace("'", "\""))
    .map(text => text.replace("-u0027", "'"))
    .map(text => text.replace("-u0022", "\\\""))
    .map(text => Json.parse(text))
```
Como se puede apreciar, se han llamado a las funciones por un orden en específico, siendo el patrón dos el primero en ser llamado, para luego seguir con el patrón uno y finalizar con el patrón tres, esto se hace porque, de llamarlos en un orden distinto, los caracteres a reemplazar no serían reemplazados correctamente, provocando así que la fila se vuelva un JSON no válido. Una vez terminada la limpieza de la columna crew, se ha finalizado con la limpieza de datos desde el lenguaje de programación Scala. 
## **Trabajo con base de datos**
Antes que nada, para poder realizar la tarea de población de la base de datos es necesario que ya tengamos nuestra base de datos bien definida, incluyendo sus relaciones, en específico, la relación de muchos a muchos. Esto es porque en dicha relación se debe de crear una tabla adicional entre las dos tablas necesarias.

Lo primero que debemos de hacer es importar las librerías que nos ayudarán en este proceso de carga de datos. Entre ellas tenemos a scalikejdb, mysql-connector-j y por último logback-classic. Entre ellas, la que más nos interesa es mysql-connector-j, ya que gracias a esa librería nos podremos conectar a nuestra base de datos desde el lenguaje de programación Scala. A continuación se muestran las importaciones que se deben hacer para poder realizar la carga de datos.
```Scala
libraryDependencies += "org.scalikejdbc" %% "scalikejdbc" % "4.0.0"
libraryDependencies += "com.mysql" % "mysql-connector-j" % "8.0.31"
libraryDependencies += "ch.qos.logback" % "logback-classic"  % "1.2.3"
```
```Scala
import scalikejdbc._
```
