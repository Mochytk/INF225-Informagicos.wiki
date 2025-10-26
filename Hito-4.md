## Concerns, atributos de calidad y decisiones de arquitectura ¿Qué no puede fallar?:

 * No puede caerse la página, siempre arriba (Availability)
 * La pagina tiene que ser usable (No puede ir a tirones, optimizada) (Rendimiento)
 * Si queremos añadir algo, no tiene que generar conflicto (Modificabilidad)


## Diseño y requisitos derivados de los concerns:
Acciones en base a estos concerns:
 * Ya que se nos pide que la pagina este siempre disponible, hemos hecho más comprobaciones ante errores para que la página no se caiga ante un escenario distinto del ideal
 * Como queremos que la pagina este óptimizada para todos los dispositivos, hemos prescindido de añadir animaciones.
 * Analizar si realmente trabajamos en torno a la modificabilidad

## Trade-offs y riesgos:
Identificación de Trade-offs:
 * Para tener un rendimiento optimizado no hemos tenido en cuenta el apartado estético

Identificación de Riesgos:
 * Al no estar conectados a la API de google, la información de los usuarios no se actualiza remotamente, lo que nos afecta en la disponibilidad para nuevos usuarios

## Evaluación de HU'S:



## Actualización de artefactos y código: