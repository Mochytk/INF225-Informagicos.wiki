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

## Evaluación de HU'S: (WIP)

### ¿Qué está implementado?
 * HU005: Alumno 2 (Revisión alumno): Fue implementado el endpoint 'ensayos/<id>/results/<resultado_id>/review' que devuelve las preguntas, la respuesta del alumno, si fue correcta o no, y campos de explicación. En el Frontend, corresponde a la página 'RevisionEnsayo.vue' el cual tiene filtro de preguntas correctas/incorrectas/todas, un botón de 'Ver explicación'.
 * Criterio 1 (Alumno puede ver lista, filtrar incorrectas, ver explicaciones): IMPLEMENTADO.
 * Criterio 2 (Docente edita explicaciones desde la app): NO IMPLEMENTADO / DESestimado en este hito, ya que es editable desde Django Admin, su implementación en la interfaz de docente queda para un próximo hito.


 * HU001: Docente 2: Fue implementado el endpoint 'results_summary' que muestra gráficos por tipo, por pregunta y por etiqueta. En el Frontend se puede visualizar en 'EnsayosResultados.vue' que muestra los gráficos (finalmente sólo 'tortas' por etiqueta), listado de preguntas con % correctas, y al hacer click obtiene 'question_breakdown' para ver desglose por opción.
 * Criterio 1 (gráficos por tipo/etiquetas): IMPLEMENTADO (donuts por etiqueta)
 * Criterio 2 (desglose por pregunta on-click): IMPLEMENTADO (endpoint question_breakdown + view que muestra opciones y %).

### Pruebas hechas (4 tests unitarios en 'ensayo/tests.py'):
 * test_submit_ensayo_exitoso
 * test_submit_ensayo_payload_invalido
 * test_ensayos_completados_usuario_autenticado
 * test_ensayos_completados_usuario_no_autenticado

### Reiteraciones de HU's
Para la HU005 se omitió temporalmente que el docente pueda editar explicaciones desde su interfaz en la página, funcionalidad que fue agregada en este hito para cumplir con el segundo criterio de aceptación. Para ambos hitos, y para la página en general, se mejoró el aspecto visual del sitio para tener una consistencia a nivel de CSS. Para la HU001 quedó pendiente la documentación, que también fue agregada en la issue correspondiente de este repositorio.


## Actualización de artefactos y código:

