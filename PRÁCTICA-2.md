# Limpieza y validación de datos.
## Descripción de la actividad.
En esta práctica se elabora un caso práctico orientado a aprender a identificar los datos
relevantes para un proyecto analítico y usar las herramientas de integración, limpieza,
validación y análisis de las mismas.

En ella, se desarrollan las siguientes competencias del Máster de Data Science:

● Capacidad de analizar un problema en el nivel de abstracción adecuado a cada
situación y aplicar las habilidades y conocimientos adquiridos para abordarlo y
resolverlo.

● Capacidad para aplicar las técnicas específicas de tratamiento de datos (integración,
transformación, limpieza y validación) para su posterior análisis.

## Resolución
En este apartado, se hará un estudio de la parte teórica de esta actividad. En los ficheros subidos se encuentra el procedimiento paso a paso, tanto el código como los resultados obtenidos.

### Descripción del dataset. ¿Por qué es importante y qué pregunta/problema pretende responder?

Hemos decidido analizar el dataset  de los pasajeros del Titanic.

El conjunto de datos está formado por 891 filas, además del encabezado, con las siguientes variables:
* survived: Supervivencia, si el registro es un cero nos indica que no sobrevivió y con un 1 sí sobrevivio.
* pclass: clase de ticket. Opciones: 1=Primera, 2= Segunda, 3= Tercera.
* name: Nombre del pasajero.
* sex: Sexo.
* age: Edad.Si la edad es inferior a 1, aparece fraccional. Además, si esta es estimada, aparecerá de la forma xx.5.
* stbsp: Hermanos o conyuges a bordo del Titanic.
* parch: Padre o hijos a bordo del Titanic.
* ticket: Número del ticket.
* fare: Tarifa del pasajero.
* cabin: Número de cabina.
* embarked: Puerto de embarque.

Este conjunto de datos puede responder a las causas de las muertes en el naufragio del Titanic, pudiendo establecer modelos sobre las cuasas relativas a la mortandad entre los diferentes tipos de pasajeros.
También puede facilitar un modelo de interés sobre qué variables han influido en las muertes.

### Integración y selección de los datos de interés a analizar.
Antes de comenzar con la limpieza de los datos, procederemos a realizar la lectura del fichero en formato CSV.

Además, a través de la función _class_ comprobaremos el tipo de datos al que corresponde cada variable del dataset.

Por último, se transforma en factor los campos que hemos considerado necesarios, ene ste caso, 'survived' y 'pclass', para finalmente, seleccionar los datos que consideramos de interés.

### Limpieza de los datos.

* **Ceros y elementos vacíos.**
Utilizamos la función is.na() para comprobar la existencia de datos vacíos en nuestro dataset.

Una vez ejecutado, obtenemos los siguientes resultados:
* `Pclass` está completo.
* En `Age` tenemos NAs. Concretamente 177.
* Tanto `SibSP` como `Parch` tienen valores iguales a cero. Consideramos esto totalmente normal y no requiere análisis, debido a que habrá gran parte de integrantes del pasaje que viajen solos o viajen con alguien pero que no sea de su familia.
* En la variable `Fare` tenemos valores 0. ¿Esto puede significar que hubiera viajeros que viajasen gratis o que no se tuvieran datos de lo que pagaron? Se supone que, siendo un viaje inaugural, hubo invitados. Por lo tanto, estos valores 0 no se tratarán de modo especial.
* Tenemos 687 registros que carecen del dato reflejado en `Cabin`.
* En la variable `Embarked` aparecen dos pasarejos sin clasificar en ninguno de los tres puertos. Estos dos registros los tendremos que tratar.

En este punto, en primer lugar creemos necesario imputar los 177 valores perdidos de la edad. Lo que haremos con la función `kNN` del paquete VIM.

Respecto a los pasajeros sin puerta de embarque, se estudia la probabilidad de que hayan embarcado por una u otra puerta. En este caso, vemos que hay prácticamente la misma probabilidad de que hayan embarcado en C o en S y muy poca en Q. Así que, sabiendo esto, y que la probabilidad total de haber embarcado en uno u otro puerto es bastante mayor de haber embarcado en S. Por lo tanto, asumimos que los dos pasajeros sin puerto, del camarote B28, habrán embarcado en S.
  
* **Valores extremos.**

En estadística, tales como muestras estratificadas, un valor atípico (en inglés outlier) es una observación que es numéricamente distante del resto de los datos. Las estadísticas derivadas de los conjuntos de datos que incluyen valores atípicos serán frecuentemente engañosas. Los valores atípicos pueden ser indicativos de datos que pertenecen a una población diferente del resto de las muestras establecidas.
En nuestro caso, el único caso con valore extremos, como podemos ver en el pdf que se adjunta, es la edad. Ninguno de estos valores afecta significativamente a nuestro estudio.

### Análisis de datos

Tras importar y revisar detalladamente todas las variables incluidas en nuestro dataset, hemos decidido hacer el estudio con los siguientes campos:
survived, pclass, sex, age, embarked

Cuando queremos evaluar el grado de asociación o independencia entre una variable cuantitativa y una variable categórica (y recuérdese que ésta clasifica o diferencia a los individuos en grupos, tantos como categorías tiene dicha variable), el procedimiento estadístico inferencial recurre a comparar las medias de la distribuciones de la variable cuantitativa en los diferentes grupos establecidos por la variable categórica. Si ésta tiene solo dos categorías (es dicotómica), la comparación de medias entre dos grupos independientes se lleva a cabo por el test t de Student; si tiene tres o más categorías, la comparación de medias entre tres o más grupos independientes se realiza a través de un modelo matemático más general, el Análisis de la Varianza (ANOVA). 

La distribución normal es una distribución con forma de campana donde las desviaciones estándar sucesivas con respecto a la media establecen valores de referencia para estimar el porcentaje de observaciones de los datos. Estos valores de referencia son la base de muchas pruebas de hipótesis, como las pruebas Z y t.

Los procedimientos de los estudios realizados se muestran en el pdf


### Representación de los resultados a partir de tablas y gráficas.

La representación de todas las pruebas realizadas en esta práctica se muestra en el pdf que se adjunta. En él, además se puede encontrar una explicación detallada del procedimiento.

### Conclusiones
Los estudios realizados permiten extraer conclusiones sobre la probabilidad de supervivencia  de un pasajero en función de las variables conocidas.

Durante el proceso, se han tenido que imputar datos faltantes y comprobar la existencia de valores atípicos.

Se han realizado pruebas estadísticas sobre un conjunto de datos que se correspondían con diferentes variables relativas al pasaje del naufragio del Titanic.

Las variables utilizadas no se seleccionan de manera definitiva a priori, sino que se han ido ajustando según la necesidad a lo largo del proceso de limpieza y análisis.

Así, mediante un modelo de regresión lineal, podemos hacer predicciones de supervivencia o no según datos de pasajeros del set de datos.



