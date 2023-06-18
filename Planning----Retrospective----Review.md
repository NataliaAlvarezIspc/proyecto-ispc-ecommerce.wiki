## 17/06 - Review-Retrospective - Sprint 4 ##

**_Apuntes Sprint 4 Review:_**

Cumplimos con los requerimientos solicitados para este último sprint. Hicimos algunas correcciones que creímos necesarias y eliminamos bugs que habían quedado del sprint anterior. 

Como nuevas funcionalidades, en esta estapa, realizamos la conexión de todas las páginas con el backend. Todos los cambios realizados en la página quedan asentados en la base de datos, tanto del lado del cliente como del lado del administrador. 

Es posible modificar los datos que el usuario cargó previamente. Se puede seleccionar uno o más producto del catálogo y que se vea reflejado en el carrito. A su vez, en el carrito se puede elegir forma de pago (efectivo o enbaldePago), además se pueden borrar los productos de a uno o vaciar el carrito, asimismo se pueden adicionar productos de los ya elegidos o volver al carrito para elegir otros productos.

Diseñamos una api de pago con node.js (enbaldePago) que envía un comprobante de compra. Todas las compras realizadas por el cliente quedan reflejadas en su historial.

Para la lupa se pudo implementar una búsqueda simple, debido al poco tiempo con el que contamos, que muestra un popup con los resultados de la misma.

Por el lado del administrador se puede acceder al historial de ventas. También se pueden ver, crear, modificar y eliminar los artículos, los tipos de artículos, las ofertas y los usuarios.

Utilizamos el sistema de recuperación de contraseña de django (passwordreset de restframework) para que a través de un token se pueda blanquear la contraseña. También implementamos, a través de sendmail de django, el envío del formulario de contacto, para esto hay que asentar, previamente, en settings.py un mail y una contraseña.

Realizamos un [Video Demo Sprint 4](https://www.youtube.com/watch?v=nAKpPReAxBE) en donde mostramos las nuevas funcionalidades incorporadas.


_**Apuntes Sprint 4 Retrospective:**_

Empezamos el cuatrimestre con 5 participantes, luego se sumaron tres participantes más para llegar al número solicitado de 8. Terminamos el trabajo siendo 3 participantes.

Vimos que contamos con poco tiempo para abarcar temas muy extensos y con poco contenido teórico por parte del Instituto. Fue mas pesado, en cuanto a lo que hubo que hacer, con respecto al cuatrimestre anterior. Creemos que esto provocó la deserción de tantos participantes.

Desde un principio dijimos que ibamos a terminar el proyecto como fuera y así lo hicimos. Tuvimos algunos tropiezos en el camino que fuimos superando.

Como conclusión podemos decir que pudimos, finalmente, acomodarnos al flujo de trabajo.Nos fuimos entendiendo mejor en el transcurso del cuatrimestre. Y que hicimos un buen trabajo, dado que cumplimos con los requerimientos solicitados y estamos satisfechos con lo realizado.



***

## 01/06 - Review-Retrospective - Sprint 3 // Planning - Sprint 4 ##

**_Apuntes Sprint 3 Review:_**

Cumplimos con lo solicitado para este sprint. Le agregamos funcionalidad al sitio e incluso implementamos token de validación con JWT y rutas protegidas a la navegación en base al usuario autenticado/autorizado. O sea que pudimos implementar, también, los requerimientos opcionales.

Creamos un [Video Demo Sprint 3](https://www.youtube.com/watch?v=t3DCGW4qhqg) en donde mostramos las funcionalidades que agregamos a la página.


_**Apuntes Sprint 3 Retrospective:**_

Nos vamos acomodando mejor a la cuanto a la forma de trabajo. Pudimos ir solucionando inconvenientes que se fueron presentando. Abrimos un poco más la forma de comunicación
En cuanto a los tiempos para los encuentros, pudimos acomodarnos un bien y con más frecuencia cuando fue necesario. Continuamos con la implementación de la daily en  la sección de discusiones.


_**Apuntes Planning Meeting (Sprint 4):**_

Leímos lo solicitado para el próximo sprint: 
**"Funcionalidades completas (front + back integrado)**
**Tablero de control para usuarios: Mostrar catálogo (mínimo 3 productos o servicios o suscripción). Seleccionar para comprar. Simular Pago con API Mercado Pago o similar. Tablero de control administrador CRUD básico funcional de producto y cliente. Actualizar documentación IEEE830 - tablero Kanban (project) y Wiki. Actualizado todo el proyecto en GitHub como respaldo. Demo final en video con participación de todo el equipo describiendo todas las funcionalidades.**
**OPCIONAL: Sitio publicado en Servidor"**

Para esta etapa crearemos tareas con sub-tareas para que se puedan dividir por partes, con indicaciones específicas de los pasos a seguir. Nos podremos asignar la tarea completa o algunas sub-tareas.

Seguiremos, como siempre, volcando los avances diarios en la daily y con encuentros sincrónicos los sábados. Posiblemente, también nos juntaremos a mediados de semana para ir evaluando los avances.


***

## 20/05 - Review-Retrospective - Sprint 2 // Planning - Sprint 3 ##

**_Apuntes Sprint 2 Review:_**

- Revisamos como quedó la página y la base de datos en Django.
- Cumplimos con los objetivos solicitados para el sprint 2 en cuanto a la parte de backend.
     
     - [x]  Establecer el modelo de base de datos del primer sprint en Django usando clases.
     - [x]  Establecer el sistema de usuarios en Django-Admin (registro, login y roles)
     - [x]  Crear un ABM (CRUD) de productos/servicios utilizando el panel de control de Django.
 
- En cuanto al frontend:

     - [x] Crear servicios que consuman un API Rest de prueba.
     - [x] Para realizar las peticiones http, utilizar el servicio de HttpClient. 
     - [x] Inyectar a los componentes los correspondientes servicios
     - [x] Incluir enlace de datos (Data binding).
     - [x] Incorporar la programación reactiva (asincrónica) mediante observables para la comunicación entre servicios y componentes.

Nos sigue faltando que todo el sitio sea responsive. También encontramos diferentes inconsistencias,  como diferencias en etilos de títulos, etiquetas que faltan, etc.


_**Apuntes Sprint 2 Retrospective:**_

Seguimos teniendo problemas en cuanto a la forma de trabajo. Inconvenientes que se creían solucionados, no lo fueron tanto. También continuamos teniendo dificultades en la comunicación.
En cuanto a los tiempos para los encuentros, pudimos acomodarnos un poco mejor. Continuamos con la implementación de la daily en  la sección de discusiones.



_**Apuntes Planning Meeting (Sprint 3):**_

Revisamos los objetivos a cumplir para el próximo Sprint:

_"Formularios reactivos. Tablero de control (Gestión) o Dashboard con módulos planteados en la maquetación del FrontEnd. Conexión con backend para recuperar los datos de los productos/servicios y detalles de producto/servicios. Conexión con el backend para el registro e inicio de sesión. Agregar rutas protegidas a la navegación en base al usuario autenticado/autorizado."_

Para esta etapa se crearan tareas generales para cada uno de los puntos y luego veremos si creamos subtareas para cada una.
Por otra parte se crearan tareas de las inconsistencias y bugs encontrados  en el sitio.

***

## 06/05 - Review-Retrospective - Sprint 1 // Planning - Sprint 2 ##

***Apuntes Sprint 1 Review:***

* Llegamos a realizar las tareas en un 97%. Solo quedaron pendientes tareas menores que tiene que ver con el estilo de la página.
* La página tiene navegavilidad y es responsiva.
* Tenemos el script de base de datos y los diagramas solicitados.
* Cumplimos con los lineamientos dados para el Sprint 1.


***Apuntes Sprint 1 Retrospective:***

En un principio nos costó bastante encontrarle el ritmo a la forma de trabajo ya que algunos participantes veníamos trabajando de una determinada manera desde el año pasado y al sumarse nuevos participantes hubo que explicar la metodología, esto nos llevó un tiempo de adaptación.  Hacia el final del Sprint todo fue tomando forma. Las dudas que fueron surgiendo las fuimos despejando entre todos y se armó un buen equipo de trabajo. 
También tuvimos problemas para acordar un horario de reunión semanal, no coincidían los horarios de todos. Luego pudimos implementar dos reuniones por semana. Además de la daily que completamos en la wiki cotidianamente
Vimos que la comunicación es una parte escencial del trabajo en equipo para solucionar dificultades técnicas y de desarrollo.



***Apuntes Planning Meeting - Sprint 2:***


Estuvimos revisando los objetivos a cumplir para el Sprint 2, para el cual tenemos como fecha límite el 21/05:

_**Aplicar en el frontend servicios a los componentes que lo requieran. Se sugiere con simulación consumir servicios mediante json(php), MVC en Django con conexión a base de datos(Django-Admin- CRUD).**_

Para esta etapa crearemos tareas (issue) determinadas, a saber:
* Crear servicio Ventas
* Crear servicio Login
* Crear servicio Compras
* Crear servicio Carrito
* Crear servicio Productos

Cada tarea tendrá, a su vez, dos subtareas que serán: crear clase de servicios con sus metodos y usar clase de servicios en front.
Además, Roberto hara un video explicativo

* Forma de trabajo: cada uno se asignará las tareas que realizará para este sprint, las cuales estaran creadas y se encontraran en el backlog. Una vez terminada la tarea se las subirá a la rama correspondiente de dicha tarea y solicitará el pull request para ser mergeado al dev.  Es importante ir acomodando las issue en el tablero Kanban a medida que vayamos trabajando para tener una idea en que situación estamos.

* A mediados de esta semana haremos una reunión sincrónica para evaluar la situación en la que nos encontramos y para ver si tenemos que hacer ajustes.


***

## 23/04 - Sprint 0 Review y Sprint 1 Planning ##

Apuntes de la reunión: 

**PLANNING:**

- Estuvimos revisando los requisitos a cumplir para el Sprint 1, para el  cual tenemos como fecha límite el 05/05:

     _"Convertir los archivos .html del proyecto previo, en una SPA en Angular con módulos (Layouts/Shared y Pages son un ejemplo) 
     con sus components correspondientes (HOME, REGISTRO, LOGIN, DASHBOARD).
     Crear módulos y componentes para la tienda virtual o ecommerce (PRODUCTO o SERVICIOS, PRODUCTO INDIVIDUAL, COMPRA).
     Incorporar la navegabilidad de la aplicación mediante Routing con Angular."_

En cuanto a la parte de backend, para este sprint, ya la tenemos realizada aunque puede ser que haya que hacerle algunas modificaciones.

- Realizamos conjuntamente el armado inicial del proyecto en Angular con los módulos Shared y Pages y los componentes iniciales, luego cada uno irá sumando los componentes necesarios, de acuerdo a las tareas que vayan realizando. Esta primera maquetación está subida al repositorio.

- Forma de trabajo: cada uno se asignará las tareas que realizará para este sprint, las cuales ya están creadas y se encuentran en el backlog. Luego las subirá a la rama correspondiente de cada tarea y solicitará el pull request para ser mergeado al dev. Las tareas para este sprint son todas las de maquetación y front (no las de back), para las tareas de maquetación, solo se subirá la imagen a la issue correspondiente y se dará por cerrada. Es importante ir acomodando las issue en el tablero Kanban a medida que vayamos trabajando para tener una idea en que situación estamos.

- A mediados de esta semana haremos una evaluación para de la situación en la que nos encontramos para ver si tenemos que hacer ajustes.

- Vimos la posibilidad de realizar nuestra reunión semanal otro día para que todos podamos conectarnos. Un día y horario tentativo podría ser los sábados a las 22 hs. Esto lo iremos consensuando en la semana.

**REVIEW:**

- Completamos todos los requerimiento para el Sprint 0. Incluso adelantamos algunos (backend) del Sprint 1 y el Sprint 2.
- Tenemos creadas las tareas para el Sprint 1.
- Terminamos con todas las tareas antes de la fecha solicitada (documentación, presentación del grupo y del proyecto, diagramas).
- Tuvimos dos bajas en el medio del sprint, cuando el proyecto y el grupo ya estaban presentados. Además algunos miembros tuvieron poca participación. Esto produjo una sobrecarga de tareas sobre pocos participantes.


***

## 06/04 - Sprint Planning ##

Hicimos un repaso de lo solicitado para el cuatrimestre y una evaluación para ver si lo hecho nos sirve para el nuevo proyecto. Decidimos que no era viable el proyecto anterior para los nuevos requerimientos. Haremos todo de cero.

En principio, se designó como scrum master a Natalia para la inscripción del grupo y para la creación del repositorio, dejamos en claro que todos colaboraremos en las tareas que tengamos que hacer.

Se creará, en la sección Wiki de este repositorio, la documentación para hacerla de manera colaborativa

Comenzaremos a crear issues. Al atribuirse la issue tratemos de cumplirlas en plazos cortos o avisar con antelación que no vamos a llegar a cumplirlas.

Se creara discusion para para definir tipo de e-comerce realizaremos.

Crearemos bocetos de las páginas.

Celeste armará las tablas del modelo de negocio. Evaluaremos más adelante la necesidad de incoorporar nuevas en caso de ser necesario.

Nuestras reuniones serán los Domingos a las 9 hs. El miércoles 12 o el jueves 13 trataremos de reunirnos antes de que cierre el la presentación del grupo.