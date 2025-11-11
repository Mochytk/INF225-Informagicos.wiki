## Concerns, atributos de calidad y decisiones de arquitectura 
### ¿Qué no puede fallar?

 * Queremos que la página esté disponible el 99% del tiempo (Disponibilidad/Availability)
 * La página tiene que ser usable (No puede ir a tirones, debe estar optimizada) (Rendimiento/Performance)
 * Si queremos añadir algo, no puede generar conflicto (Modificabilidad/Modifiability)


## Diseño y requisitos derivados de los concerns:
### Acciones en base a estos concerns:
 * Debido a que se nos pide que la pagina este siempre disponible, hemos hecho más comprobaciones ante errores para que la página no se caiga ante un escenario distinto del ideal.
 * Como queremos que la pagina esté optimizada para todos los dispositivos, hemos prescindido de añadir animaciones y de hacer otros cambios que podrían afectar negativamente al rendimiento.
 * Analizar si realmente trabajamos en torno a la modificabilidad, revisando si hay conflictos y evitando que se generen.

## Trade-offs y riesgos:
### Identificación de Trade-offs:
 * Para tener un rendimiento optimizado, le hemos dado menos prioridad al apartado estético de la página.

### Identificación de Riesgos:
 * Al no estar conectados a la API de Google, la información de los usuarios no se actualiza remotamente, lo que nos afecta en la disponibilidad para nuevos usuarios.

## Evaluación de HU'S:

### ¿Qué está implementado?
 * HU005: Alumno 2 (Revisión alumno): IMPLEMENTADO. Fue implementado el endpoint 'ensayos/<id>/results/<resultado_id>/review' que devuelve las preguntas, la respuesta del alumno, si fue correcta o no, y campos de explicación. En el Frontend, corresponde a la página 'RevisionEnsayo.vue' el cual tiene filtro de preguntas correctas/incorrectas/todas, un botón de 'Ver explicación'.
   * Criterio 1 (Alumno puede ver lista, filtrar incorrectas, ver explicaciones): IMPLEMENTADO. Los alumnos pueden revisar sus ensayos realizados y revisar las preguntas correctas e incorrectas.
   * Criterio 2 (Docente edita explicaciones desde la app): NO IMPLEMENTADO. Fue desestimado en este hito, ya que es editable desde Django Admin. Su implementación en la interfaz de docente queda para un próximo hito.

 * HU001: Docente 2: Fue implementado el endpoint 'results_summary' que muestra gráficos por tipo, por pregunta y por etiqueta. En el Frontend se puede visualizar en 'EnsayosResultados.vue' que muestra los gráficos (finalmente sólo 'tortas' por etiqueta), listado de preguntas con % correctas, y al hacer click obtiene 'question_breakdown' para ver desglose por opción.
   * Criterio 1 (gráficos por tipo/etiquetas): IMPLEMENTADO. Se muestran gráficos de anillos/donuts para cada elemento.
   * Criterio 2 (desglose por pregunta on-click): IMPLEMENTADO. Se implementó el endpoint `question_breakdown` junto con una vista que muestra opciones de visualización y porcentajes de respuesta.

### Pruebas hechas (4 tests unitarios en 'ensayo/tests.py'):
 * test_submit_ensayo_exitoso
 * test_submit_ensayo_payload_invalido
 * test_ensayos_completados_usuario_autenticado
 * test_ensayos_completados_usuario_no_autenticado

### Reiteraciones de HU's
Para la HU005 se omitió temporalmente que el docente pueda editar explicaciones desde su interfaz en la página, funcionalidad que fue agregada en este hito para cumplir con el segundo criterio de aceptación. Para ambos hitos, y para la página en general, se mejoró el aspecto visual del sitio para tener una consistencia a nivel de CSS. Para la HU001 quedó pendiente la documentación, que también fue agregada en la issue correspondiente de este repositorio.


## Actualización de artefactos y código:
Basado en la "Evaluación de HUs" y los "Concerns" previos, se realizaron las siguientes modificaciones en el código y los artefactos existentes.
1. Implementación criterio 2 de HU5: Se desarrollo la funcionalidad que permite al docente editar las explicaciones de las preguntas directamente desde su interfaz en la aplicación web (anteriormente solo era posible desde el administrador de Django). 
	- Rationale: La evaluación de la HU005 demostró que la funcionalidad estaba incompleta. Esta modificación era prioritaria para satisfacer el 100% de los criterios de aceptación definidos para la HU5 e impactar positivamente en el concern de Rendimiento, ya que elimina la fricción de tener que cambiar a una herramienta externa para una tarea simple.

2. Unificación de estilos CSS: Se mejoro y unifico el aspecto visual del sitio para asegurar una consistencia visual en todas las vistas, tanto en las HUs antiguas como en las nuevas.
	- Rationale: Aunque en la sección de Trade-off se menciono que se priorizo el rendimiento sobre la estética, la evaluación previamente hecha evidencio que la falta de consistencia visual afectaba la usabilidad, por lo que se aplicaron mejoras estéticas ligeras que no comprometen el concern de Rendimiento pero mejora la percepción de calidad y facilidad de uso.

3. Documentación de HU1: Se completo la documentación faltante para la HU1 en la Issues correspondiente.
	- Rationale: La "Evaluación de HUs" identifico que esta documentación estaba pendiente. Esta es una acción para mitigar riesgos asociados al concern de Modificalidad, ya que sin una documentación clara de los endpoints `results_summary` y `question_breakdown`, cualquier intento futuro de añadir o modificar algo generaría conflicto y requeriría mayor esfuerzo.

Todo el trabajo realizado para estas modificaciones fue registrado en los Issues correspondientes.

## Registro del trabajo realizado
A continuación se registra una tabla con todo lo trabajado en este hito con la información de quien participo y cuanto tiempo se empleó.

Tarea | Participantes | Tiempo Empleado (en horas) | Fecha Inicio | Fecha Termino
-- | -- | -- | -- | --
Preparación (análisis, planificación, entorno) | Todos | 0.5 hr | 17/10 | 17/10
Backend (endpoints, pruebas de datos) | Rodrigo y José | 5 hrs | 21/10 | 25/10
Frontend (componentes, gráficos, estilo) | Sergio y Martín | 1.5 hrs | 27/10 | 28/10
Pruebas y ajustes visuales | Sergio y Martín | 1.5 hrs | 29/10 | 30/10
