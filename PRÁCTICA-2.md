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
