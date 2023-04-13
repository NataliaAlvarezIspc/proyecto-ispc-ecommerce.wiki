## Especificación de requisitos de software
Proyecto: sitio de e-commerce para Heladería

-2023-

***

***

# 1. Introducción
Este documento es una Especificación de Requisitos de Software (ERS) para el Sistema de Información para la gestión de procesos y control de un sitio e-commerce. Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos de Software ANSI/IEEE 830, 1998.

> ## 1.1 Propósito
El presente documento tiene como propósito definir las especificaciones funcionales para el desarrollo de un sistema de información web que permitirá al usuario (administrador, ver [Definiciones, acrónimos y abreviaturas](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/wiki/IEEE830#15-definiciones-acrónimos-y-abreviaturas)) tener conocimiento de cuales son los pedidos para prepararlos y despacharlos. A su vez permitirá al usuario (cliente, ver [Definiciones, acrónimos y abreviaturas](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/wiki/IEEE830#15-definiciones-acrónimos-y-abreviaturas)) navegar por un catálogo y realizar pedidos.

> ## 1.2 Alcance
Esta especificación está dirigida al usuario principal del sistema y contendrá los requerimientos analizados y acordados con el usuario como así información técnica sobre el proceso de desarrollo en sí.

El sistema permitirá al usuario cliente darse de alta en el sitio. El sistema también permitirá al usuario administrador crear combos y ofertas especiales. 

El solo hecho de utilizar el sistema debería ser suficiente para darle credibilidad al sitio.

> ## 1.3 Limitaciones
* El programa no permitirá al usuario cliente hacer modificaciones sobre ofertas o combos
* Tampoco permitirá a los usuarios clientes comunicarse entre ellos, se podrán únicamente comunicar con el usuario dueño a través del formulario de contacto.
* No soportará precio de compra por debajo del establecido en el sitio.
* No permitirá que los usuarios borren sus cuentas.

> ## 1.4 Personal involucrado


| Nombre | Rol | Responsabilidad | Información de contacto 
| ----- | ----- | ----- | ----- | 
| Natalia Alvarez | Desarrolladora / Scrum Master | Desarrollo / Coordinación | natalia.humanista@gmail.com |
| Roberto Alfonso | Desarrollador | Desarrollo y Testing | rpgrca@gmail.com |
| Braian Axel Troncoso | Desarrollador | Desarrollo y Testing| troncosobraianaxel@gmail.com |
| Brian Almada | Desarrollador | Desarrollo | brianalexisalmada84@gmail.com |
| Claudia Bottero | Desarrolladora | Desarrollo | clotibottero@yahoo.com.ar |
| Ahumada María Celeste | Desarrollador | Desarrollo| ahumadamariaceleste@gmail.com |
| Karina Alejandra Acevedo | Desarrolladora  | Desarrollo | acevedokarinaalejandra@gmail.com |
| Tamara Arias| Desarrolladora | Desarrollo| tamsarias@gmail.com |

> ## 1.5 Definiciones, acrónimos y abreviaturas

| Nombre | Descripción |
| ----- | ----- |
| ERS | Especificación de Requisitos de Software |
| RF | Requerimiento Funcional |
| RNF | Requerimiento No Funcional |
| Administrador | Persona que utilizará el sistema para gestionar altas y bajas de productos, ofertas y combos |
| Cliente | Persona que utilizará el sistemas para realizar compras |
| Combo | Oferta combinada comprando dos o mas artículos |
| Artículos | Productos que se venden |
| Oferta | Artículos puestos a un precio menor por determinado tiempo |

> ## 1.6 Referencias

| Título del Documento | Referencia |
| ----- | ----- |
| Standard IEEE 830 - 1998 | IEEE |

> ## 1.7 Resumen
Este documento consta de 3 (tres) secciones. Esta sección es la Introducción y proporciona una visión general de la ERS. En la sección 2 se da una descripción general del sistema, con el fin de conocer la perspectiva del producto, las características de los usuarios, restricciones, supuestos y dependencias que afectan al desarrollo, sin entrar en  excesivos detalles. En la sección 3 se definen los requisitos específicos que debe satisfacer el sistema, detalle de historias de usuarios (US) y de los diferentes Sprint.

***

# 2. Descripción General

> ## 2.1 Perspectiva del producto 
El sistema será un producto diseñado para trabajar en entornos web. Contendrá autenticación de clientes, posibilidad de crear nuevos clientes, dar de alta productos, realizar compras.

> ## 2.2 Características de los usuarios

| Tipo de usuario | Formación | Actividades |
| --------------- | --------- | -------------------------------------------------------------------------------------------|
| Administrador | Manejo de herramientas informáticas | Control y manejo del sistema en general, alta y baja de lotes, alta y baja de consignatarios, creación de subastas, etc. |
| Cliente | Manejo de entornos web | Revisar el catálogo, seleccionar productos, comprar productos, revisar compras, etc. |

> ## 2.3 Restricciones

* Interfaz para ser usada con internet.
* Lenguajes y tecnologías en uso: HTML, CSS, JavaScript, TypeScript, Django y Angular.
* El sistema se diseñará según un modelo cliente/servidor.
* El sistema deberá tener un diseño e implementación sencillos, independiente de la plataforma o del lenguaje de programación.
* No se contemplan operaciones paralelas por fuera de las descriptas en el sistema.

***

# 3. Requisitos específicos

> ## 3.1 Product Backlog

* [#US01](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/14): Como usuario cliente nuevo cuando quiero usar el sitio entonces tengo que registrarme.
* [#US02](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/16): Como usuario cliente existente cuando quiero usar el sitio entonces tengo que loguearme con usuario y contraseña.
* [#US03](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/18): Como usuario administrador del sitio cuando quiero crear nuevos tipos de producto entonces utilizo la página de tipos de producto.
* [#US04](https://github.com/NataliaAlvarezIspc/proyecto-ispc-ecommerce/issues/20): Como usuario administrador cuando quiero crear un nuevo producto entonces voy a la página de ABM de productos.
* [#US05] ()
* [#US06] ()
* [#US07] ()
* [#US08] ()
* [#US09] ()
* [#US10] ()
* [#US11] ()
* [#US12] ()
* [#US13] ()
* [#US14] ()
* [#US15] ()
* [#US16] ()
* [#US17] ()
* [#US18] ()
* [#US19] ()
* [#US20] ()

> ## 3.2 Sprints

| Nro de sprint     | 0                                                                                                       |
|-------------------|---------------------------------------------------------------------------------------------------------|
| Sprint Backlog    | #US01, #US02, #US03, #US04, #US05, #US06, #US07, #US08, #US09, #US10, #US11, #US12, #US13, #US14, #US15, #US16, #US17, #US18, #US19, #US20 |
| Responsabilidades |                                                                                                         |
| Calendario        | INICIO: 17/04/2023 - CIERRE: 21/04 /2023                                                                |
| Inconvenientes:                                                                                                             |


| Nro de sprint     | 1                                                                                                       |
|-------------------|---------------------------------------------------------------------------------------------------------|
| Sprint Backlog    |  |
| Responsabilidades |                                                                                                         |
| Calendario        | INICIO: 01/05/2023 - CIERRE: 05/05/2023                                                                 |
| Inconvenientes:    


