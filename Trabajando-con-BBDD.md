<div align="justify">

<div align="center">
  <img src="https://academiaandroid.com/wp-content/uploads/2014/05/sqlite370_banner.gif" width="300px" >
</div>


## ¿Por qué tan importante el uso de Bases de Datos en Android?

  Antes de comenzar a profundizar en el motor de Base de Datos SQLite, es conveniente aclarar la importancia de usar un almacén de datos para nuestras aplicaciones Android, que nos proporcionarán un nivel extra a la hora de desarrollar Apps para dispositivos móviles.

  Si bien es cierto que no todas las aplicaciones requieren de la potencia de una base de datos, debido principalmente a que no necesitan almacenar mucha información, los nuevos desarrollos para aplicaciones empresariales, hacen cada vez más necesaria su implementación.

  Los motores de Base de Datos facilitan separar la lógica de negocio del componente visual que nos proporciona la interfaz de usuario, y del código __‘trasero’__ que proporciona toda la funcionalidad de la aplicación, permitiéndonos implementar el conocido __patrón de diseño MVC  (Modelo-Vista-Controlador)__.

  _Gran parte de su importancia se debe al ciclo de vida de una aplicación Android, que puede ocasionar el cierre de la aplicación para la liberación de recursos, haciendo evidente la necesidad de un almacén de datos que mantenga la persistencia de los datos ante este tipo de situaciones_.


### Motor de Base de Datos SQLite

<div align="center">
  <img src="https://miracomosehace.com/wp-content/uploads/2020/04/icono-de-sql-y-android-studio.jpg" width="300px" >
</div>


  [__SQLite__](http://www.sqlite.org/) _es una librería software que posibilita la gestión de bases de datos relacionales_.

  A diferencia de otros gestores de base de datos cliente-servidor, no está implementado de manera independiente al programa con el que establece comunicación, más bien forma parte de él, integrándose en su estructura, formando lo que ___se denomina un gestor de base de datos embebido o empotrado. Por lo tanto, todas las operaciones de base de datos se manejan dentro de la aplicación mediante llamadas y funciones contenidas en la librería SQLite___.

#### Características más destacadas de SQLite:
  - Escrito en C y rodeado de un envoltorio Java proporcionado por el SDK de Android.
  - Base de Datos de hasta 2 Terabytes de tamaño.
  - Gestión de Base de Datos transaccional, autocontenido, sin servidor ni configuración.
  - Permite campos de tipo BLOB–>Binary Large Object para almacenar archivos binarios grandes como puede ser una imagen.
  - Posibilita las relaciones entre tablas.
  - Es posible trabajar con Bases de Datos virtuales en memoria, sin archivo físico.
  - Software libre cuyo código fuente es de dominio público y [licencia GPL](http://es.wikipedia.org/wiki/GNU_General_Public_License).

#### Desventajas

  La __utilización de una base de datos SQLite en un app__, es un poco complicada; si se ve desde el punto de vista de que amerita una gran cantidad de procesos de codificación para poder organizar las tablas en la que serán mostrados los datos.

  También complica un poco la utilización de la aplicación; debido a que, si la base de datos no está en la nube, sino, que es parte de la aplicación, esto puede conllevar a un aumento del espacio necesitado para su utilización.

## Interactuar con la BBDD

  En este punto y teniendo en cuenta los datos que debemos de gestionar, __debemos identificar las operaciones que vamos a realizar sobre la BBDD. Como todo sistema de datos, las operaciones básicas a realizar son__, en el 99% un ___CRUD___:

  <div align="center">
    <img width="400px" src="https://www.dorusomcutean.com/wp-content/uploads/2020/03/crud.jpg">
  </div>

  </br>

  Cada una de estas __acciones__ llevan asociadas un tipo de __operación__ en la cualquier sistema de almacenamiento que se este utilizando.

  | Acción | Método |
  | --- | --- |
  | Create | 	insert |
  | Read | get |
  | Update |	update |
  | Delete | delete |
 

</div>