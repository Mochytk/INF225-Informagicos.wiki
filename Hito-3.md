## Descomposición de tareas de HU implementada

## Test Cases

Las pruebas fueron realizadas con la librería Unittest mediante el archivo `app/paes/ensayos/tests.py`.
### Endpoint 1: Listado de Ensayos
- Prueba 1: Obtener listado de ensayos existentes (Camino feliz)
- Prueba 2: Obtener listado de ensayos cuando no existen (Valor frontera)

### Endpoint 2: Creación de Ensayos
- Prueba 3: Crear un ensayo con datos válidos (Camino feliz)
- Prueba 4: Intentar crear un ensayo con datos inválidos (Caso de error)

### Resultados:
Adjunto el output del archivo .py:
```
Iniciando pruebas para el API de Ensayos.
test_1_crear_ensayo_exitoso (__main__.TestEnsayoAPI.test_1_crear_ensayo_exitoso)
Prueba 3: Verifica la creación exitosa de un ensayo con datos válidos. ... Ejecutando: test_1_crear_ensayo_exitoso
FAIL
test_2_crear_ensayo_invalido (__main__.TestEnsayoAPI.test_2_crear_ensayo_invalido)
Prueba 4: Verifica que la API rechace la creación de un ensayo con datos inválidos. ... Ejecutando: test_2_crear_ensayo_invalido
FAIL
test_3_listar_ensayos_con_contenido (__main__.TestEnsayoAPI.test_3_listar_ensayos_con_contenido)
Prueba 1: Verifica que se pueda obtener una lista de ensayos. ... Ejecutando: test_3_listar_ensayos_con_contenido
FAIL
test_4_recuperar_ensayo_existente (__main__.TestEnsayoAPI.test_4_recuperar_ensayo_existente)
Prueba adicional: Verifica que se pueda recuperar un ensayo específico por su ID. ... Ejecutando: test_4_recuperar_ensayo_existente
skipped 'No se pudo ejecutar porque no se creó un ensayo previamente.'
Finalizando pruebas para el API de Ensayos.

======================================================================
FAIL: test_1_crear_ensayo_exitoso (__main__.TestEnsayoAPI.test_1_crear_ensayo_exitoso)
Prueba 3: Verifica la creación exitosa de un ensayo con datos válidos.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/jose/Documentos/GitHub/INF225-Informagicos/app/paes/ensayos/tests.py", line 48, in test_1_crear_ensayo_exitoso
    self.assertEqual(response.status_code, 201)
AssertionError: 404 != 201

======================================================================
FAIL: test_2_crear_ensayo_invalido (__main__.TestEnsayoAPI.test_2_crear_ensayo_invalido)
Prueba 4: Verifica que la API rechace la creación de un ensayo con datos inválidos.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/jose/Documentos/GitHub/INF225-Informagicos/app/paes/ensayos/tests.py", line 62, in test_2_crear_ensayo_invalido
    self.assertEqual(response.status_code, 400)
AssertionError: 404 != 400

======================================================================
FAIL: test_3_listar_ensayos_con_contenido (__main__.TestEnsayoAPI.test_3_listar_ensayos_con_contenido)
Prueba 1: Verifica que se pueda obtener una lista de ensayos.
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/jose/Documentos/GitHub/INF225-Informagicos/app/paes/ensayos/tests.py", line 71, in test_3_listar_ensayos_con_contenido
    self.assertEqual(response.status_code, 200)
AssertionError: 404 != 200

----------------------------------------------------------------------
Ran 4 tests in 0.011s

FAILED (failures=3, skipped=1)

```

### Conclusión:
Casi todos los casos de prueba fallan y uno es omitido. Sin embargo, esto no es malo, ya que nos permite determinar elementos de la página que falten corregir.