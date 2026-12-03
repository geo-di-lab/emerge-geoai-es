# Introducción a la IA geoespacial

*Nota: Esta traducción fue generada automáticamente y puede contener errores o imprecisiones. Consulta la [versión original en inglés](https://geo-di-lab.github.io/emerge-geoai/docs/ch2/lesson2.html).*

La IA geoespacial, o GeoAI, combina la inteligencia artificial, la ciencia geoespacial y el análisis de datos. Este campo aplica técnicas de aprendizaje automático y aprendizaje profundo a datos vinculados con ubicaciones, lo que permite extraer información de imágenes satelitales, fotografías aéreas, datos de GPS y otras fuentes de información espacial.

El componente espacial distingue a la GeoAI de otras aplicaciones de inteligencia artificial. El análisis con GeoAI tiene en cuenta dónde se encuentran los elementos, cómo se relacionan espacialmente con su entorno y cómo cambian los patrones a través de los paisajes y con el paso del tiempo.

---

## Capacidades emergentes para el monitoreo ambiental

### Procesamiento de imágenes satelitales a gran escala

Los satélites capturan diariamente petabytes de datos de observación de la Tierra. Los algoritmos de GeoAI pueden analizar imágenes de continentes enteros, una tarea que sería imposible realizar manualmente.

Los modelos de GeoAI pueden identificar patrones ambientales sutiles, como señales tempranas de estrés en la vegetación antes de que aparezca un color marrón visible, cambios graduales en las líneas costeras, la expansión de asentamientos informales o el avance de condiciones de sequía en distintas regiones.

### Análisis multitemporal

La GeoAI puede comparar de forma consistente una misma ubicación durante diferentes períodos. Al analizar décadas de archivos satelitales, estos sistemas revelan tendencias ambientales a largo plazo, patrones estacionales y alteraciones repentinas. Este componente temporal es fundamental para comprender los efectos del cambio climático, la dinámica de los ecosistemas y la influencia humana sobre los paisajes.

### Procesamiento multiespectral e hiperespectral

Los satélites capturan datos más allá de la luz visible, incluidas bandas infrarrojas, térmicas y de radar. La GeoAI procesa simultáneamente estas múltiples dimensiones espectrales para obtener información que no es visible para el ojo humano, como la salud de las plantas mediante la absorción de clorofila, el contenido de humedad del suelo, las islas de calor urbanas o la composición de minerales.

### Comprensión del contexto espacial

Los modelos avanzados de GeoAI reconocen relaciones espaciales e información contextual. El sistema comprende que un pequeño cuerpo de agua rodeado de bosque es ecológicamente diferente de uno rodeado de terrenos agrícolas, o que la función de un edificio se relaciona con su forma, tamaño y el contexto de su vecindario.

---

## Ciencia participativa y teledetección

La ciencia participativa proporciona observaciones esenciales a nivel del terreno que permiten validar y mejorar los análisis de teledetección. Cuando las personas voluntarias registran mediciones de la calidad del agua, cambios en el uso del suelo o especies locales, crean datos de referencia sobre el terreno que ayudan a confirmar lo que los satélites observan desde el espacio.

La teledetección proporciona una cobertura espacial continua, mientras que la ciencia participativa ofrece observaciones detalladas y verificadas en puntos específicos. La GeoAI conecta estas escalas:

- Las personas voluntarias toman muestras de la calidad del agua en lugares accesibles de los ríos
- Los satélites monitorean toda la cuenca hidrográfica
- Los modelos de GeoAI conectan las mediciones puntuales con los patrones de sedimentos, algas y temperatura observados por los satélites
- El sistema estima la calidad del agua en toda la red fluvial, incluidas las zonas de difícil acceso

---

## Qué hace diferente a la GeoAI

### Las cosas cercanas se parecen

La [primera ley de la geografía de Tobler](https://gisgeography.com/tobler-first-law-of-geography/) establece que "todo está relacionado con todo lo demás, pero las cosas cercanas están más relacionadas que las distantes". Por ejemplo, dos patios traseros en la misma calle suelen tener árboles parecidos, un clima parecido y mosquitos parecidos. Esto se conoce como **autocorrelación espacial**.

Esto es importante cuando ponemos a prueba un modelo de IA. Una forma común de probar un modelo es ocultar el 20% de los datos, entrenar con el otro 80% y revisar las respuestas en la parte oculta. Si los puntos ocultos están justo al lado de los puntos de entrenamiento, la prueba es demasiado fácil. El modelo ya ha visto casi el mismo lugar. Su puntuación parece mejor de lo que realmente es.

Una prueba más justa oculta áreas completas del mapa a la vez. Así, el modelo debe hacer predicciones para lugares que nunca ha visto. Probarás ambos tipos de pruebas en el Capítulo 6.

### Dónde busca la gente determina los datos

Los datos de ciencia participativa provienen de lugares a los que las personas voluntarias pueden llegar: cerca de casas, escuelas, parques y carreteras. Muchas menos observaciones provienen de pantanos, granjas o vecindarios con menos personas voluntarias. Esto se llama **sesgo de muestreo**.

El sesgo de muestreo puede confundir a un modelo de IA. Si la mayoría de los reportes de mosquitos provienen de ciudades, un modelo puede aprender que "los mosquitos viven donde vive la gente", en parte porque ahí es donde la gente buscó. Los buenos proyectos de GeoAI miden este sesgo y lo toman en cuenta. Lo mapearás en el Capítulo 3 y lo corregirás en el Capítulo 7.

---

## Creación de sistemas eficaces de GeoAI y ciencia participativa

Una integración exitosa requiere una recopilación de datos estandarizada:
- Fotografías con GPS y metadatos consistentes
- Formularios de observación estructurados que la GeoAI pueda procesar
- Coordinación temporal entre el paso de los satélites y las observaciones de campo
- Mecanismos de control de calidad para los datos enviados

Las personas voluntarias también deben recibir beneficios por sus contribuciones:
- Mapas personalizados que muestren cómo sus datos mejoran el análisis regional
- Predicciones para su área local basadas en conjuntos de datos combinados
- Notificaciones cuando las imágenes satelitales confirmen sus observaciones
- Reconocimiento cuando sus datos contribuyan a investigaciones publicadas

Los sistemas eficaces proporcionan:
- Aplicaciones móviles que orientan la recopilación de datos sin exigir conocimientos técnicos
- Retroalimentación visual que muestra cómo las observaciones de las personas voluntarias se relacionan con las imágenes satelitales
- Aprendizaje progresivo, en el que las tareas iniciales son sencillas y luego avanzan hacia observaciones más complejas
- Redes de apoyo comunitario para resolver problemas y compartir conocimientos

La combinación de la ciencia participativa y la GeoAI nos permite comprender y monitorear con precisión las condiciones ambientales. Tus observaciones desde el terreno, junto con la perspectiva de los satélites desde el espacio y la capacidad de procesamiento de la inteligencia artificial, impulsan el conocimiento científico y respaldan decisiones ambientales basadas en evidencia dentro de tu comunidad.