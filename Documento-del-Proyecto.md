[![Build Status](https://travis-ci.com/wadobo/decide.svg?branch=master)](https://travis-ci.com/wadobo/decide) [![Codacy Badge](https://app.codacy.com/project/badge/Grade/6a6e89e141b14761a19288a6b28db474)](https://www.codacy.com/gh/decide-update-4-1/decide-update-4.1/dashboard?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=decide-update-4-1/decide-update-4.1&amp;utm_campaign=Badge_Grade) [![Codacy Badge](https://app.codacy.com/project/badge/Coverage/6a6e89e141b14761a19288a6b28db474)](https://www.codacy.com/gh/decide-update-4-1/decide-update-4.1/dashboard?utm_source=github.com&utm_medium=referral&utm_content=decide-update-4-1/decide-update-4.1&utm_campaign=Badge_Coverage)

decide-single-juanymedio-fork-1
=====================================

* Curso Escolar: 2023/2024
* Asignatura: Evolución y Gestión de la Configuración
* Grupo/s: 2 y 3

### Implicación de los miembros del equipo

| Miembro del Equipo | Implicación |
| --- | --- |
| Barea Jiménez, Antonio | 10 |
| Granados López, Manuel Jesús | 0 |
| Labrador Ledezma, Orlando José | 10 |
| Martín Sotelo , Guillermo | 10 |
| Suarez García, Antonio José | 10 |
| Vázquez Rodríguez, Fausto | 10 |

### Enlaces de interés

* Repositorio de Código: https://github.com/decide-single-juanymedio-fork-1/decide
* Repositorio de Documentos (Google Drive): https://drive.google.com/drive/folders/19LGNyF4xr5029QE9C7xV_CGXSFVDUFZY?usp=drive_link
* Servicio de Comunicación (Servidor de Discord): https://discord.gg/g62rQtZB
* Despliegue en Local: http://localhost:8081
* Despliegue en Docker: http://localhost:8000
* Despliegue en Vagrant: http://localhost:8080
* Pruebas de Carga (Locust): http://localhost:8089

### Indicadores del proyecto

| Miembro del Equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| --- | --- | --- | --- | --- | --- | --- |
| Barea Jiménez, Antonio | 83 | 27 | 537 | 10 | 12 | Traducciones, lenguaje ofensivo, exportar/importar censo y despligue con docker |
| Granados López, Manuel Jesús | - | - | - | - | - | Abandonó el proyecto |
| Labrador Ledezma, Orlando José | HH | XX | YY | ZZ | II | Descripción breve |
| Martín Sotelo , Guillermo | 64 | 16 | 383 | 8 | 8 | Doble confirmación para voto. Creación registro de usuario. Despliegue en vagrant |
| Suarez García, Antonio José | 69 | 30 | 759 | 10 | 11 | Páginas de login y principal. Formulario de modificación del usuario y login de admin y login por email |
| Vázquez Rodríguez, Fausto | 74 | 19 | 621 | 6 | 7 | Clases de recuento: Apportionment destinado al reparto de escaños y Preferences a la ordenación |
| **TOTAL** | **tHH** | **tXX** | **tYY** | **tZZ** | **tII** | **Todos los anteriores** |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

- **Horas:** Número de horas empleadas en el proyecto
- **Commits:** Solo contar los commits hechos por miembros del equipo, no los commits previos
- **LoC (líneas de código):** Solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
- **Test:** Solo contar los tests realizados por el equipo nuevos
- **Issues:** Solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
- **Incremento:**  Principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos

El proyecto empezó a ser de tipo part gestionando la coordinación con otros dos equipos más de trabajo. Pero conforme fue avanzando el desarrollo se vio la imposibilidad de llevarlo a cabo, y se optó por pasar a un single. Esto ha provocado que no haya que hacer integración con otros equipos.

Resumen ejecutivo
=====================================

Nuestra labor en un principio consistía en desarrollar funcionalidades a los módulos `booth` y `store` al empezar siendo un Proyecto ‘Part’, pero con la decisión unánime de los integrantes de nuestro equipo de cambiar a ser un proyecto ‘Single’, hemos tocado múltiples módulos ya que no se tomó en cuenta el enfocarnos en alguno en específico, sino que se desarrollaron funcionalidades en base a los intereses que presentara cada miembro del equipo, asegurándose de que no se realizaran desarrollos en el mismo modulo al mismo tiempo o por lo menos avisar con antelación que se empezaría a trabajar en dicho modulo.

A continuación, se da un resumen de la implementación realizada utilizando los ‘issues’ creados en el repositorio del proyecto en GitHub para trabajar en ellos:

- **Issue #2 Feature – Doble check:**
  Implementación de un pop-up para confirmar la respuesta deseada en una votación.

- **Issue #5 Feature – Lenguaje ofensivo:**
  No permitir un lenguaje ofensivo en las votaciones, preguntas ni tampoco en las opciones.

- **Issue #8 Feature – Autenticación por email:**
  Añadir el campo email a `user` para que este sirva para hacer login.

- **Issue #10 Feature – Exportación de censo:**
  Implementar la posibilidad de exportar el censo.

- **Issue #11 Feature – Importación de censo desde Excel:**
  Implementar la posibilidad de importar el censo para las votaciones desde un archivo Excel.

- **Issue #14 Feature – Traducir la interfaz al español:**
  Traducción de la interfaz de `decide` al español.

- **Issue #15 Feature – Traducir la interfaz a otros idiomas:**
  Traducción de la interfaz de `decide` a otros idiomas (francés).

- **Issue #16 Feature – Formulario registro usuarios:**
  Documento HTML que incluya un formulario con capacidad de crear nuevos usuarios.

- **Issue #18 Feature – Mostrar información en tiempo real:**
  Implementación de estadísticas a las votaciones abiertas y cerradas (con tally aplicado).

- **Issue #21 Feature – Crear módulo de recuento:**
  Crear un módulo de recuento donde aplicar técnicas más específicas de recuento como el método D’Hondt. Esta implementación fue cambiada a estar directamente implementada en el modulo `voting` debido a los conflictos que se presentaban con Docker.

- **Issue #28 Feature – Agregar gráficas de resultados:**
  Mostrar gráficas de los resultados de las votaciones cerradas (con tally).

- **Issue #37 Feature – Añadir email al usuario y al registro de usuario:**
  Añadir el atributo email al usuario, así como la posibilidad de registrar un email a su cuenta.

- **Issue #39 Feature – Crear vista de login:**
  Añadir una vista de inicio a la aplicación en la que se muestre la marca del producto y le permita al usuario realizar distintas acciones como registrarse o iniciar sesión, así como los métodos necesarios para iniciar sesión.

- **Issue #41 Feature – Iniciar sesión con el correo electrónico:**
  Añadir la posibilidad al usuario de iniciar sesión con su correo electrónico en lugar de su nombre de usuario.

- **Issue #42 Feature – Permitir al admin iniciar sesión desde el inicio:**
  Permitir al administrador o cualquier otro usuario con permisos de superusuario iniciar sesión desde la página de inicio, sin necesidad de escribir la URL `/admin` en el navegador.

- **Issue #45 Feature – Notificar por email a usuarios de votación:**
  Notificación automática a usuarios pertenecientes al censo de una votación recién iniciada.

- **Issue #46 Feature – Página principal con información del usuario:**
  Añadir una página principal que le permita al usuario acceder a información personal, como las encuestas en las que ha participado o su perfil personal.

- **Issue #57 Feature – Notificación cuando el usuario es añadido a una nueva votación:**
  Añadir una notificación a la página principal cuando el usuario es añadido a una nueva votación. Desde esta nueva notificación se mandará al usuario a la votación.

- **Issue #59 Feature – Resetear votaciones:**
  Implementada acción de reset sobre las votaciones en la vista de admin, llevando a las votaciones seleccionadas a su estado inicial (como recién creada).

- **Issue #66 Feature – Modificar información del usuario:**
  Permitir al usuario modificar su información personal, como el nombre de usuario o el correo electrónico.

Como se puede observar con las funcionalidades implementadas, se le ha dado un enfoque de mejora en la accesibilidad de la aplicación facilitando tanto el manejo como la interacción sobre diferentes aspectos de `Decide`.



### 1. Descripción del sistema



### 2. Visión global del proceso de desarrollo



### 3. Entorno de desarrollo

El entorno de desarrollo que elegimos para la ejecución de nuestro proyecto fue una parte esencial de nuestro proceso de trabajo colaborativo y despliegue eficiente. La selección de Ubuntu 23.04 como sistema operativo común para todos los miembros del equipo proporcionó una base uniforme, asegurando coherencia en el desarrollo y ejecución del proyecto.

En términos de gestión de versiones, optamos por Git y GitHub, aprovechando las capacidades de control de versiones distribuido para facilitar la colaboración. Cada miembro contribuyó al repositorio, que era un fork del repositorio de Decide proporcionado por la asignatura. Este enfoque permitió el seguimiento eficiente de cambios, la resolución de conflictos y la integración continua de nuevas funcionalidades.

Python 3.10 fue el lenguaje principal utilizado en nuestro proyecto. Para la configuración del entorno de desarrollo, instalamos las herramientas de desarrollo de Python, como "python3-dev" y "python3-env". Además, creamos un entorno virtual utilizando el gestor de entornos virtuales de Python para aislar nuestras dependencias y evitar conflictos entre versiones de bibliotecas.

La configuración del entorno virtual incluyó la instalación de las bibliotecas y frameworks necesarios, definidos en el archivo "requirements.txt". Este archivo contenía especificaciones detalladas de versiones para bibliotecas clave como Django, pycryptodome, djangorestframework, y otras, asegurando la consistencia en el desarrollo y evitando posibles problemas de compatibilidad.

La elección de PostgreSQL como sistema de gestión de bases de datos se basó en su reputación de ser una solución robusta y eficiente para grandes conjuntos de datos. PostgreSQL proporcionó la confiabilidad y el rendimiento necesarios para nuestra aplicación.

En lo que respecta al entorno de desarrollo integrado (IDE), todos los miembros del equipo optaron por Visual Studio Code debido a su versatilidad y extensa compatibilidad con extensiones. La integración directa con herramientas de control de versiones como Git facilitó la colaboración y la administración del código fuente.

Para el despliegue de nuestra aplicación, elegimos Vagrant en combinación con VirtualBox. Vagrant ofreció un entorno de desarrollo reproducible, mientras que VirtualBox facilitó la creación y gestión de máquinas virtuales para el despliegue de la aplicación en distintos entornos.

En el ámbito de los contenedores, utilizamos Docker en la versión 2.3.3, siguiendo prácticas recomendadas. Docker simplificó el empaquetado de nuestra aplicación y sus dependencias en contenedores, lo que facilitó la portabilidad y aseguró una consistencia entre los entornos de desarrollo y producción.

Nuestro flujo de trabajo se mantuvo alineado con la configuración existente en el repositorio de Decide, adoptando un enfoque ágil que incluía integración continua y pruebas automatizadas para garantizar la calidad del código antes de cada despliegue.

En conclusión, nuestro entorno de desarrollo fue una combinación cuidadosamente seleccionada de herramientas y tecnologías que facilitaron la colaboración efectiva, un desarrollo eficiente y un despliegue confiable de nuestra aplicación Decide. Esta infraestructura permitió una integración armoniosa de tecnologías clave, asegurando la coherencia y la calidad del proyecto.

### 4. Ejercicio de propuesta de cambio

Propondremos para el cambio el acceso por certificación digital.

Será necesario crear una issue en nuestro repositorio de github. Esta issue puede emplear uno de los dos templates que hemos incorporado al repositorio, en este caso usaremos el de Feat. Nombraremos la issue como "Feat - Acceso certificado". Otorgaremos una prioridad que variará entre "Critical", "High", "Medium" y "Low", así como una breve descripción. Como complemento se le añadirán las distintas labels disponibles y se le asignará la issue a un miembro del equipo y a una rama.

La rama creada será nombrada como la issue pero se eliminiarán los espacios innecesarios y los que no puedan ser eliminados se reemplazarán por "_" quedando la rama como "Feat-Acceso_Certificado".

El miembro que llevará a cabo la tarea se traerá esta rama a su máquina y trabajará en ella. 

Los commits seguirán la estructura de conventional commits, y estos deberán contener avances completos, ya sea el código del incremento, sus tests correspondientes o ambos.

Tras realizar todo el código necesario y hacer su debido commit, el miembro con el issue asignado pedirá la pull request desde github. La rama será comparada (y en un futuro mergeada) a la rama "develop", siendo esta la rama que recibe todos los incrementos testeados y aceptados.

Otro miembro del equipo, normalmente aquel que esté disponible lo antes posible, bajará a su equipo la rama que solicitó el pull request y comprobará el correcto funcionamiento del código. Tras un resultado positivo, aprobará la pull request y esta rama será mergeada con la rama develop.

La issue abierta será cerrada tanto en el apartado "issues" del repositorio como en el tablero kanbam del apartado "projects" del repositorio.

### 5. Conclusiones y trabajo futuro

Durante el trascurso de este proyecto hemos atravesado distintas dificultades, la más notoria fue la transformación de proyecto part a proyecto single. Este cambio conllevo una pequeña reestructuración del trabajo pendiente por realizar.

Tras repartir el trabajo, decidimos mantener la estructura GitFlow, puesto que estabamos familiarizados con ella y temíamos desarrollar el código frente a develop por posibles errores durante la realización del código.
