## Descomposición de tareas de HU implementada
### Tareas de Preparación
	-Crear rama git: feature/alumno-revision y hacer commit del estado actual.
	-Realizar backup de base de datos.

### Tareas de Modelado y persistencia
	-Añadir a ‘Pregunta’: ‘explicación_texto’ y ‘explicacion_url’ para mostrar explicaciones rápidas sin crear modelos nuevos.
	-Verificar migraciones.

### Tareas de Backend (endpoints)
	-Implementar endpoint para listar ensayos completados por el alumno (para poder devolver los ensayos con sus resultados que el alumno ya completó).
	-Implementar endpoint de revisión donde muestre las preguntas con su la opción elegida, la correcta, y sus respectivas explicaciones.
	-Implementar endpoint para que el docente pueda escribir o editar explicaciones.
	-Asegurar permisos de que el alumno solo pueda ver sus resultados y que el docente solo pueda escribir explicaciones.

### Tareas de Frontend (navegación en la interfaz de usuario)

	-Agregar lista de ensayos completados por el alumno dentro de la página de ‘Revisión de ensayo’.
	-Al seleccionar cada lista, dirigir a una página de revisión con un render de lista de preguntas con enunciado, respuesta marcada, indicador de si es correcto o no y botón de explicación que despliegue texto o url de video.
	-Tener un filtro para el alumno que muestre: Todas las preguntas; Solo las correctas; Solo las incorrectas.
	-Tener una interfaz para que el docente edite la explicación.

### Tareas de Admin
	-Hacer visible la edición desde el Admin (si no se puede hacer desde la página del docente)
	-Probar el flujo completo: docente añade explicación (Desde el Admin o la página) → alumno hace ensayo → alumno entra a revisión y ve explicación
	-Documentar los endpoints nuevos, cómo revisar los ensayos como alumno y cómo editar explicaciones como Admin o Docente desde página.

## Test Cases

Las pruebas fueron realizadas con la librería Unittest mediante el archivo `app/paes/ensayos/tests.py`.
### Endpoint 1: Envío de Ensayos
Este endpoint se utiliza para que un alumno envíe sus respuestas de un ensayo.
- Prueba 1: Enviar un ensayo con respuestas válidas (Camino feliz)
- Prueba 2: Intentar enviar un ensayo con datos inválidos (Caso de error)

### Endpoint 2: Historial de Ensayos Completados
Este endpoint permite a un alumno ver los ensayos que ya ha rendido.
- Prueba 3: Obtener historial de ensayos de un usuario autenticado (Camino feliz)
- Prueba 4: Intentar obtener el historial sin estar autenticado (Caso de error)
### Detalles

Caso de Prueba | Inputs | Contexto de Ejecución | Salida Esperada
-- | -- | -- | --
Prueba 1: Envío Exitoso | Un POST a la URL con un payload JSON válido.  Ej: [{"pregunta_id": 1, "opcion_id": 2}] | • El usuario está autenticado como "alumno". • El ensayo (<id>) existe en la BBDD. | • Código de estado 201 CREATED. • Una respuesta JSON con el resultado_id y el puntaje.
Prueba 2: Envío Inválido | Un POST a la URL con un payload JSON inválido.  Ej: {"respuestas": "texto"} | • El usuario está autenticado como "alumno". | • Código de estado de error 400 BAD REQUEST.
Prueba 3: Historial Autenticado | Un GET a la URL (sin datos de entrada). | • El usuario está autenticado como "alumno". • La BBDD tiene ensayos completados para ese alumno. | • Código de estado 200 OK. • Una respuesta JSON con la lista de ensayos rendidos.
Prueba 4: Historial No Autenticado | Un GET a la URL (sin datos de entrada). | • El usuario NO está autenticado (cliente anónimo). | • Código de estado de error 401 UNAUTHORIZED.

### Resultados:
Adjunto el output del archivo .py:
```
--- Iniciando Pruebas: Historial de Ensayos Completados ---
▶️ Ejecutando: test_ensayos_completados_usuario_autenticado
✅ Resultado: ¡Correcto!
.▶️ Ejecutando: test_ensayos_completados_usuario_no_autenticado
✅ Resultado: ¡Correcto!
.--- Finalizando Pruebas: Historial de Ensayos Completados ---

--- Iniciando Pruebas: Envío de Ensayos ---
▶️ Ejecutando: test_submit_ensayo_exitoso
✅ Resultado: ¡Correcto!
.▶️ Ejecutando: test_submit_ensayo_payload_invalido
✅ Resultado: ¡Correcto!
.--- Finalizando Pruebas: Envío de Ensayos ---

----------------------------------------------------------------------
Ran 4 tests in 1.126s

OK
Destroying test database for alias 'default'...

```

### Conclusión:
Los resultados demuestran que las 4 pruebas unitarias pasaron exitosamente validando que las funcionalidades críticas son estables. Se confirmó que el envío de ensayos y la consulta de historial operan como se espera. Finalmente las pruebas de error verifican que la API es robusta y segura contra accesos no autorizados.

## Registro del trabajo realizado
A continuación se registra una tabla con todo lo trabajado en este hito con la información de quien participo y cuanto tiempo se empleó.

Tarea | Participantes | Tiempo Empleado (en horas) | Fecha Inicio | Fecha Termino
-- | -- | -- | -- | --
Elección de HU prioritaria | Todos | 1 hr | 24/09 | 24/09
Desarrollo de HU | Rodrigo y José | 8.5 hrs | 01/09 | 05/10
Elección de  Endpoints y Casos de prueba | Todos | 2 hrs | 24/09 | 24/09
Desarrollo de código Unittest y realización correcta de pruebas | Sergio y Martín | 7 hrs | 05/10 | 12/10
