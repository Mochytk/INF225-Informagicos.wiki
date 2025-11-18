## Análisis de calidad de Software con Sonarqube
### Quality Issues
[Link Issues views.py](https://sonarcloud.io/project/issues?fileUuids=AZpTuu86gKRKi1DAHULb&issueStatuses=OPEN%2CCONFIRMED&id=Mochytk_INF225-Informagicos)
![Quality Issues](https://github.com/user-attachments/assets/642ce2c5-9553-45c1-a328-a7a45327e581)

[Link Issues EnsayosResultados.vue](https://sonarcloud.io/project/issues?fileUuids=AZpTuu88gKRKi1DAHUTF&issueStatuses=OPEN%2CCONFIRMED&id=Mochytk_INF225-Informagicos)

![Quality Issues EnsayosResultados.vue](https://github.com/user-attachments/assets/3f2d84a6-f24f-41f5-8c87-49247daa1195)

### Issues escogidos

La primera quality issue que fue determinada para corregir fue dentro de la sección de código de 'views.py', la cual correspondía a: Define a constant instead of duplicating literal 'Permisos insuficientes' 4 times. Esta issue fue seleccionado ya que es un fallo trivial que se duplique el string, por lo que extraer el literal a una constante mejora la mantenibilidad y elimina este smell.

![ladeviews py](https://github.com/user-attachments/assets/a77db262-e8e6-4a26-9345-943aa3a6a8c4)



La segunda quality issue fue encontrada en 'EnsayoResultados.vue', la cual correspondía a: prefer old.replaceWith(newCanvas) over parent.replaceChild(newCanvas, old). Se eligió esta ya que es una recomendación de estilo para que el código sea más legible y evite errores.

![ladeensayoresultados vue](https://github.com/user-attachments/assets/ef26b7e3-dae6-4b44-a316-00c33b810b24)


## Mejoramiento de la HU 

Para solucionar la issue hallada en 'views.py', se eliminaron literales repetidos del mensaje de permiso. Ahora 'Permisos insuficientes' está definido una sola vez como constante 'PERMISO_DENEGADO' y todas las respuestas 403 la usan. Esto con el objetivo de reducir duplicación y mejorar la mantenibilidad del código.

![Sección de código views py re-visionada](https://github.com/user-attachments/assets/409bf0d8-e073-4ce6-87b3-dc941b1bc512)


En cuanto a la segunda quality issue, en lugar de usar siempre 'parent.replaceChild(newCanvas, old)' ahora se usa 'old.replaceWith(newCanvas)'. Aquello reduce la posibilidad de errores y soluciona el error detectado en SonarQube, sin cambiar la lógica de dibujo.

![Sección de código EnsayoResultados vue re-visionada](https://github.com/user-attachments/assets/f75ea7d9-3b69-4e5c-afae-cd1c1e4a9226)


## Pruebas de carga con Apache JMeter (WIP)

### Pruebas
* Bombardeo del Inicio de Sesión
  * Objetivo: Bombardear la página con inicios de sesión aleatorios.
  * Frecuencia: 100 intentos/segundo
  * Duración: 10 segundos
* Envío masivo de ensayos.
  * Objetivo: Saturar la función de envío de ensayos bombardeando a la plataforma con envíos.
  * Frecuencia: Aprox. 100 envíos/segundo
  * Duración: 10 segundos
* Consulta masiva de historial de ensayos
  * Objetivo: Medir el comportamiento del servidor ante la realización de muchas consultas simultáneas.
  * Frecuencia: Aprox. 100 consultas/segundo
  * Duración: 10 segundos

Para este hito, se ejecutó la prueba 2 (Envío masivo de ensayos).

### Resultados Prueba 2
* Response Time Graph
<img width="1096" height="561" alt="image" src="https://github.com/user-attachments/assets/b84ec40f-06cd-4fab-8163-af065948b14d" />

* Summary Report
<img width="1110" height="116" alt="image" src="https://github.com/user-attachments/assets/6b5cb8b1-a6f8-4ebc-90ef-cdf4f257c2da" />


## Re-estimación de la HU

### Planning Poker
A la hora de seleccionar los Story Points para las historias de usuario, se ha decidido, como grupo, mantener la escala:

![Story-point-estimation-cheat-sheet-600x399](https://blog.ones.com/hs-fs/hubfs/Story%20Points%20table.png?width=1185&height=666&name=Story%20Points%20table.png)

Se discutió en grupo las razones de cada uno de mantener o cambiar el puntaje a cada HU involucrada, así se llegó a un consenso final sobre el puntaje a asignar.

#### HU 001: Profesor 1
##### Consenso: 8 puntos

Consideramos que la dificultad de esta tarea se ha mantenido aún con la pericia adquirida durante el semestre, el hecho de necesitar crear una base de datos que sea fácilmente manipulable para un cliente con el cual no se tiene comunicación constante, además de que la base de datos es increíblemente complicada, el principal criterio para mantener este puntaje son las dependencias y el conocimiento previo de la tarea.

#### HU 002: Alumno 1
##### Consenso: 3 puntos

Consideramos que el puntaje de esta HU debe disminuir debido, principalmente al criterio de las dependencias y del esfuerzo en tiempo, además que contábamos con más conocimiento que "Almost nothing".

#### HU 003: Profesor 2
##### Consenso: 8 puntos

Consideramos que el puntaje de esta HU debe aumentar, debido al poco conocimiento que teníamos la mayoría al inicio, pocos habíamos tenido experiencia generando gráficos, además que el problema principal es conectar todo para que los gráficos sirvan a su función tanto estética como, valga la redundancia, funcional (Que sean representativos y a su vez que estén distribuidos de una forma fácil de interpretar, que no esté uno en una esquina y otro en otra).

#### HU 004: Profesor 3
##### Consenso: 13 puntos

La dificultad de esta HU no cambió debido al criterio de conocimiento previo, como grupo ninguno tiene ni una percepción de cómo conectar Google Classroom con nuestra plataforma, además de tomar bastante tiempo, sobre todo en la investigación de cómo funciona y la cantidad de dependencias que podría llegar a tener, cantidad que también es desconocida para nosotros.

#### HU 005: Alumno 2
##### Consenso: 3 puntos

La dificultad de esta HU se mantiene debido a que, como ya se implementó, conocemos el tiempo que tomo y con eso podemos establecer un criterio preciso de esfuerzo requerido, que fueron alrededor de 18 horas, lo que hace que no entre en la categoría de los 2 puntos, sino que se vea obligada a subir a los 3 y mantenerse ahí, ya que aún nos quedaban alrededor de 30 horas de tiempo para dedicarle, y aún así se mantenía en la escala de 3, además de que teníamos conocimiento previo de cómo empezar a desarrollar la HU y no tenía tantas dependencias.

## Registro del trabajo realizado (WIP)
A continuación se registra una tabla con todo lo trabajado en este hito con la información de quien participo y cuanto tiempo se empleó.

Tarea | Participantes | Tiempo Empleado (en horas) | Fecha Inicio | Fecha Termino
-- | -- | -- | -- | --
Análisis de calidad mediante Sonarqube | Todos | 2 hrs | 10/11 | 10/11
Mejoramiento de la HU | Rodrigo y Sergio | 3.5 hrs | 11/11 | 13/11
Re-estimación de las HU | Todos | 1 hrs | 11/11 | 11/11
Pruebas de carga Apache JMeter | José y Martín | 7 hrs| 11/11 | 17/11

