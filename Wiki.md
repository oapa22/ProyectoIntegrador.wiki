# Proyecto Integrador

| **Integrantes**  | **Docente**     |
|------------------|-----------------|
| Jonathan Coronel | Manuel Valarezo |
| Orly Flores      | Jorge López     |
| Oliver Pinos     | Jorge López     |

## **Drescripción de los datos**

| **Nombre de columna** | **Tipo de dato** | **Propósito**                                                                | **Observaciones**                                                                                                                                                                        |
|-----------------------|------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| index                 | Int              | Almacenar el Primary Key de la tabla.                                        | Cuenta numérica que empieza desde el 0, nunca se repite y no puede ser nulo.                                                                                                             |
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

## **Análisis exploratorio**

## **Limpieza**

## **Trabajo con base de datos**