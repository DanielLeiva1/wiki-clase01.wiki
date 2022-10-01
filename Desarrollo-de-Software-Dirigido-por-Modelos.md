# Bienvenido Desarrollo de Software Dirigido por Modelos
## Wiki -->Conocer el manejo de lenguaje de marcado [markdown](https://markdown.es/)
### 1.3 El desarrollo de software dirigido por modelos (MDD)

El Desarrollo de Software Dirigido por Modelos MDD (por sus siglas en inglés: Model Driven software Development) se ha convertido en un nuevo
paradigma de desarrollo software. MDD promete mejorar el proceso de construcción de software basándose en un proceso guiado por modelos
y soportado por potentes herramientas. El adjetivo “dirigido” (driven) en MDD, a diferencia de “basado” (based), enfatiza que este paradigma
asigna a los modelos un rol central y activo: son al menos tan importantes como el código fuente. Los modelos se van generando desde los más abstractos a los más concretos a través de pasos de transformación y/o refinamientos, hasta llegar al código aplicando una última transformación. La transformación entre modelos constituye el motor de MDD.

Los puntos claves de la iniciativa MDD fueron identificados en [Booch04b] de la siguiente forma:
1. El uso de un mayor nivel de abstracción en la especificación tanto del problema a resolver como de la solución correspondiente, en relación con los métodos tradicionales de desarrollo de software.
2. El aumento de confianza en la automatización asistida por computadora para soportar el análisis, el diseño y la ejecución.
3. El uso de estándares industriales como medio para facilitar las comunicaciones, la interacción entre diferentes aplicaciones y productos, y la especialización tecnológica.

La figura 1-3 muestra la parte del proceso de desarrollo de software en donde la intervención humana es reemplazada por herramientas auto-
máticas. Los modelos pasan de ser entidades contemplativas (es decir, artefactos que son interpretadas por los diseñadores y programadores)
para convertirse en entidades productivas a partir de las cuales se deriva la implementación en forma automática.

![Imagen 1](http://scielo.sld.cu/img/revistas/rcci/v15n1//2227-1899-rcci-15-01-37-gf4.png)

|El problema real|El modelo|El programador|la implementación|
|-----------------|-----------------|-----------------|-----------------|
|orden|clase|programador|try
|item|secuencia|PC|catch


Lo que sigue es un breve resumen de la naturaleza y la razón de cada
uno de estos elementos clave.

**Abstracción:** El enfoque de MDD para incrementar los niveles de abs-
tracción es definir lenguajes de modelado específicos de dominio cuyos

conceptos reflejen estrechamente los conceptos del dominio del proble-
ma, mientras se ocultan o minimizan los aspectos relacionados con las

tecnologías de implementación. Estos lenguajes utilizan formas

sintácticas que resultan amigables y que transmiten fácilmente la esen-
cia de los conceptos del dominio. Por otra parte, el modelo permite redu-
cir el impacto que la evolución tecnológica impone sobre el desarrollo de

aplicaciones, permitiendo que el mismo modelo abstracto se materialice
en múltiples plataformas de software. Además, la propiedad intelectual
usualmente asociada a una aplicación, deja de pertenecer al reino del
código fuente y pasa a ser parte del modelo.

