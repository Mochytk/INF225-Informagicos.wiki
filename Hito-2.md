## Objetivos y criterios de éxito del proyecto
### Objetivos
El objetivo principal de nuestro proyecto es desarrollar una plataforma web y móvil accesible y robusta para la realización de ensayos PAES, orientada a estudiantes y docentes de la red de colegios SIP. Para lograrlo, nos proponemos:
* 1) Diseñar un sistema de gestión de contenido que permita a los docentes crear y administrar ensayos y preguntas.
* 2) Facilitar el seguimiento del progreso de los estudiantes, mediante herramientas que ayuden a los docentes visualizar resultados individuales y grupales, con indicadores claros de rendimiento.
* 3) Integrar la plataforma con los sistemas institucionales existentes, como Google Workspace y otras APIs utilizadas por la red, para permitir una gestión eficiente de usuarios, autenticación y análisis de datos.
* 4) Ofrecer distintos perfiles de usuario (alumno, docente y visualizador de reportes), con accesos personalizados que respondan a las necesidades y responsabilidades de cada rol.
* 5) Sincronizar la lista de alumnos de los cursos de Google Classroom que tienen los docentes para facilitar la subida de pruebas a estos cursos.

### Criterios de Éxito
Para verificar que los objetivos han sido alcanzados, se establecerán los siguientes criterios medibles:
* En relación al objetivo i.: El docente deberá tener autonomía en la creación y administración de ensayos y/o preguntas sin necesidad de acudir al equipo de soporte.
* En relación al objetivo ii.: Se permite la visualización efectiva de reportes de desempeño con informes por alumno, curso y colegio, accesibles desde la cuenta del docente y/o visualizador de reportes entregando información útil y accesible sobre el rendimiento estudiantil.
* En relación al objetivo iii.: Autenticación exitosa y automática de los usuarios mediante un 'login' y asociación correcta con sus datos institucionales sin crear duplicaciones ni errores. Por otro lado, las API's de extracción de datos deben consultar y obtener información correctamente para consolidar los resultados en un análisis posterior.
* En relación al objetivo iv.: La interfaz funciona sin errores críticos, asegurando que todos los usuarios, según su perfil, puedan acceder y usar la plataforma correctamente.
+ En relación al objetivo v.: A la hora de publicar ensayos, el docente tiene la opción de publicarla para un curso de Google Classroom y esta le aparecerá en la plataforma a todos los alumnos pertenecientes a este curso.

## Actores relevantes
- Estudiante: Debe poder recibir y realizar ensayos a través de la página. Además, debe poder ver sus resultados al finalizar un ensayo, obteniendo así una retroalimentación para futuros ensayos.
- Docente: Puede crear ensayos y/o agregar preguntas, además de poder ver los resultados de sus estudiantes.

## Diagrama de contexto
![Copia de Diagrama en blanco](https://github.com/user-attachments/assets/b67111f5-90a9-4101-b7c8-56e5aae0cb33)

## Modelo de dominio
<img width="1760" height="1360" alt="Copia de Clase UML (1)" src="https://github.com/user-attachments/assets/89665622-7be0-446e-b1d9-9dc84d86fd2a" />

## Proceso descrito por el cliente
Lorem ipsum
## Escala Planning Poker HU
Vamos a considerar una escala donde 1 punto equivale a 1 hora trabajada. Con un rango de 1 a 20 puntos.