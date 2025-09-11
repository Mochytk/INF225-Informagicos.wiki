## Objetivos y criterios de éxito del proyecto
### Objetivos
El objetivo principal de nuestro proyecto es desarrollar una plataforma web y móvil accesible y robusta para la realización de ensayos PAES, orientada a estudiantes y docentes de la red de colegios SIP. Para lograrlo, nos proponemos:
* 1. Diseñar un sistema de gestión de contenido que permita a los docentes crear y administrar ensayos y preguntas.
* 2. Facilitar el seguimiento del progreso de los estudiantes, mediante herramientas que ayuden a los docentes a visualizar resultados individuales y grupales, con indicadores claros de rendimiento.
* 3. Integrar la plataforma con los sistemas institucionales existentes, como Google Workspace, Google Classroom y otras APIs utilizadas por la red, para permitir una gestión eficiente de usuarios, autenticación y análisis de datos.
* 4. Ofrecer distintos perfiles de usuario (alumno, docente y visualizador de reportes), con accesos personalizados que respondan a las necesidades y responsabilidades de cada rol.
* 5. Incorporar y analizar datos históricos provenientes de fuentes oficiales (como la plataforma de datos abiertos del Mineduc) y de ensayos anteriores, para enriquecer la evaluación del desempeño de los estudiantes.

### Criterios de Éxito
Para verificar que los objetivos han sido alcanzados, se establecerán los siguientes criterios medibles:

* En relación al objetivo i.: El docente deberá tener autonomía en la creación y administración de ensayos y/o preguntas sin necesidad de acudir al equipo de soporte.
* En relación al objetivo ii.: Se permite la visualización efectiva de reportes de desempeño con informes por alumno, curso y colegio, accesibles desde la cuenta del docente y/o visualizador de reportes entregando información útil y accesible sobre el rendimiento estudiantil.
* En relación al objetivo iii.:

  * Autenticación exitosa y automática de los usuarios mediante un 'login' y asociación correcta con sus datos institucionales sin crear duplicaciones ni errores.
  * Sincronización correcta con Google Classroom: los docentes pueden importar listas de alumnos y asignar ensayos a cursos, garantizando que los alumnos visualicen y respondan las evaluaciones en la plataforma.
* En relación al objetivo iv.: La interfaz funciona sin errores críticos, asegurando que todos los usuarios, según su perfil, puedan acceder y usar la plataforma correctamente.
* En relación al objetivo v.:

  * Los datos históricos del Mineduc y de ensayos anteriores deben cargarse e integrarse correctamente al sistema.
  * Los reportes deben poder generar gráficos y análisis que combinen tanto los resultados actuales como los datos históricos, aportando valor agregado al proceso de preparación de los estudiantes.

---

¿Quieres que te prepare también una breve justificación de por qué se añadieron estos objetivos/criterios (como pide el Hito 2), para que quede listo para tu entrega?


## Actores relevantes
- Estudiante: Debe poder recibir y realizar ensayos a través de la página. Además, debe poder ver sus resultados al finalizar un ensayo, obteniendo así una retroalimentación para futuros ensayos.
- Docente: Puede crear ensayos y/o agregar preguntas, además de poder ver los resultados de sus estudiantes.

## Diagrama de contexto
![Copia de Diagrama en blanco](https://github.com/user-attachments/assets/b67111f5-90a9-4101-b7c8-56e5aae0cb33)

## Modelo de dominio
![Modelo de Dominio](https://github.com/user-attachments/assets/89665622-7be0-446e-b1d9-9dc84d86fd2a)

## Proceso descrito por el cliente (actualizado con nuevos requerimientos)
El proyecto consiste en el desarrollo de una plataforma web y móvil para la realización de ensayos online de la Prueba de Acceso a la Educación Superior (PAES), orientada a los estudiantes de la red de colegios SIP. El objetivo principal es proporcionar una herramienta robusta y accesible que permita a los alumnos prepararse de manera efectiva para la prueba, al mismo tiempo que otorga a los docentes herramientas de seguimiento y análisis del rendimiento.

La plataforma contempla las siguientes funcionalidades base:
- Diseño responsivo, adaptable a dispositivos móviles y navegadores de escritorio.
- Gestión de contenido: banco de preguntas por asignatura y creación de ensayos.
- Perfiles de usuario diferenciados (docentes y alumnos).
- Integración con APIs institucionales SIP para obtener información de alumnos y docentes sin duplicidad de datos.
- Seguimiento docente del progreso y resultados de sus estudiantes.
- APIs de extracción de datos para integración con el data warehouse institucional.
- Autenticación mediante Google, permitiendo identificar a cada usuario y su rol.
- Gestión de ensayos: los docentes pueden asignar ensayos a cursos y los alumnos rendirlos desde la plataforma.

Nuevos requerimientos solicitados por el cliente:
- Carga de datos históricos: integración con datos abiertos del Mineduc y con resultados pasados de ensayos internos de la institución.
- Autoevaluación con preguntas “libres”: opción de marcar preguntas del banco como libres, para que los alumnos puedan practicar de forma personalizada según contenidos específicos.
- Evaluación de resultados mejorada: generación de gráficos por etiquetas de preguntas, porcentajes de respuestas correctas y análisis con base en datos históricos.
-Integración con Google Classroom: sincronización de listas de alumnos y posibilidad de asignar ensayos directamente a cursos de Classroom.

## Planing Poker
A la hora de seleccionar los Story Points para las historias de usuario, se ha decidido ocupar el siguiente formato para que cada miembro del grupo pueda decidir por discreción propia:

![Story-point-estimation-cheat-sheet-600x399](https://blog.ones.com/hs-fs/hubfs/Story%20Points%20table.png?width=1185&height=666&name=Story%20Points%20table.png)

Se discutió en grupo las razones de cada uno de darle cada puntaje a cada HU involucrada, para así llegar a un consenso final sobre el puntaje a asignar.

## Story Points
A continuación, se expondrán las Story points finales asignadas con sus respectivas explicaciones.
### HU 001: Profesor 1
#### Consenso: 8 puntos

La necesidad de crear una base de datos que sea facilmente manipulable para un cliente con el cual no se tiene comunicación constante y muy posiblemente no directa junto al grupo que no posee experiencia en desarrollo de bases de datos a un nivel profesional es una de las razones por las que se terminó asignando este puntaje. Sumado a esto, el grupo además tiene que aprender a manejar la base de datos abierta proveida por el Mineduc.

### HU 002: Alumno 1
#### Consenso: 5 puntos

Si bien en la práctica esta HU no suena algo dificil de implementar, si que hay que asegurarse de adaptar la HU dentro de la arquitectura del software que se está desarrollando, por lo que además habria que hacer mayores esfuerzos a la hora de crear la estructura de la base de datos y la forma en la que el proyecto interactua con ella. 

### HU 003: Profesor 2
#### Consenso: 5 puntos

La necesidad de hacer nuevas consultas a la base de datos es considerada una tarea relativamente sencilla con un sistema lo suficientemente bien diseñado. El problema principal viene de la carencia de conocimiento a la hora de mostrar gráficas junto con las tecnologias de desarrollo web, ya que si bien ya se tiene un poco de experiencia previa haciendo uso de librerias como matplot, es necesario hacerlo mediante HTML/Javascript/CSS para poder lograr el mismo resultado en este contexto.

### HU 004: Profesor 3
#### Consenso: 13 puntos

La necesidad de utilizar una API creada por una de las empresas más grandes del mundo orientada a proyectos de una escala lo suficientemente densa ya es una idea lo suficientemente intimidante dentro del grupo, la cantidad de información contenida dentro de su documentación puede ser un gran obstáculo a la hora de aprender a usar esta tecnologia.

### HU 005: Alumno 2
#### Consenso: 3 puntos

Se ha considerado que la implementación de esta HU es una tarea bastante sencilla, de manera lógica ya se tiene conocimiento el como desarrollarlo, pero la falta de experiencia en desarrollo web todavía puede suponer un obstáculo a considerar.
