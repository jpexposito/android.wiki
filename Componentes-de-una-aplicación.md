<div align="justify">

<div align="center">
  <img src="https://s1.eestatic.com/2015/02/25/elandroidelibre/el_androide_libre_13759428_182382711_374x365.jpg" width="400px" >
</div>

</br>

Existe una serie de elementos clave que resultan imprescindibles para desarrollar aplicaciones en Android. En este apartado vamos a realizar una descripción inicial de algunos de los más importantes. En los siguientes apartados se describirá __un conjunto de buenas prácticas para su desarrollo__.

## Vista (View)

  Las vistas son los elementos que componen la interfaz de usuario de una aplicación: por ejemplo, un botón o una entrada de texto. Todas las vistas van a ser objetos descendientes de la clase __View__, y por tanto, pueden ser definidas utilizando código Java. Sin embargo, ___lo habitual será definir las vistas utilizando un fichero XML y dejar que el sistema cree los objetos por nosotros a partir de este fichero___. Esta forma de trabajar es muy similar a la definición de una página web utilizando código HTML.

## Layout

  Un layout es un conjunto de vistas agrupadas de una determinada forma. Vamos a disponer de diferentes tipos de layouts para organizar las vistas de forma lineal, en cuadrícula o indicando la posición absoluta de cada vista. ___Los layouts también son objetos descendientes de la clase View___. Igual que las vistas, _los layouts pueden ser definidos en código_, aunque __la forma habitual de definirlos es utilizando código XML__.
 
## Actividad (Activity)

  Una aplicación en Android va a estar formada por un conjunto de elementos básicos de visualización, coloquialmente conocidos como pantallas de la aplicación. En Android cada uno de estos elementos, o pantallas, se conoce como actividad. Su función principal es la creación de la interfaz de usuario. Una aplicación suele necesitar varias actividades para crear la interfaz de usuario. Las diferentes actividades creadas serán independientes entre sí, aunque _todas trabajarán para un objetivo común_. ___Una actividad se define en una clase descendiente de Activity y utiliza un layout para que define su apariencia___.

  <div align="center">
    <img src="https://i0.wp.com/www.itcsolutions.eu/wp-content/uploads/2011/08/Example_sketch.jpg?zoom=2" width="300px" >
  </div>

  </br>
 
### Fragmentos (Fragment)

  La llegada de las tabletas trajo el problema de que las aplicaciones de Android ahora deben soportar pantallas más grandes. Si diseñamos una aplicación pensada para un dispositivo móvil y luego la ejecutamos en una tableta, el resultado no suele resultar satisfactorio.

  Para ayudar al diseñador a resolver este problema, en la versión 3.0 de Android aparecen los fragments. Un fragment está formado por la unión de varias vistas para crear un bloque funcional de la interfaz de usuario. Una vez creados los fragments, podemos combinar uno o varios fragments dentro de una actividad, según el tamaño de pantalla disponible.

  El uso de fragments puede ser algo complejo, es un concepto importante en Android y todo programador ha de saber utilizarlos. Véase el anexo.

### Servicio (Service)

  Un servicio es un proceso que se ejecuta __“detrás”__, sin la necesidad de una interacción con el usuario. Es algo parecido a un demonio en Unix o a un servicio en Windows. Se utilizan cuando queramos tener en ejecución un código de manera continua, aunque el usuario cambie de actividad. En Android disponemos de dos tipos de servicios: servicios locales, que son ejecutados en el mismo proceso, y servicios remotos, que son ejecutados en procesos separados.

## Intención (Intent)
Una intención representa la voluntad de realizar alguna acción; como realizar una llamada de teléfono, visualizar una página web. Se utiliza cada vez que queramos:
- Lanzar una actividad.
- Lanzar un servicio.
- Enviar un anuncio de tipo broadcast.
- Comunicarnos con un servicio.

Los componentes lanzados pueden ser internos o externos a nuestra aplicación. También utilizaremos las intenciones para el intercambio de información entre estos componentes.

<div align="center">
  <img src="  https://guardianproject.info/wp-content/uploads/2014/01/Android-Intents.png" width="300px" >
</div>

</br>

## Receptor de anuncios (Broadcast Receiver)

Un receptor de anuncios recibe anuncios broadcast y reacciona ante ellos. Los anuncios broadcast pueden ser originados por el sistema (por ejemplo: Batería baja, Llamada entrante) o por las aplicaciones. Las aplicaciones también pueden crear y lanzar nuevos tipos de anuncios broadcast. Los receptores de anuncios no disponen de interfaz de usuario, aunque pueden iniciar una actividad si lo estiman oportuno.

<div align="center">
  <img src="https://i0.wp.com/www.edureka.in/blog/wp-content/uploads/2013/01/broadcast.png?zoom=2
" width="300px" >
</div>

</br>

## Proveedores de Contenido (Content Provider)

En muchas ocasiones las aplicaciones instaladas en un terminal Android necesitan compartir información. Android define un mecanismo estándar para que las aplicaciones puedan compartir datos sin necesidad de comprometer la seguridad del sistema de ficheros. Con este mecanismo podremos acceder a datos de otras aplicaciones, como la lista de contactos, o proporcionar datos a otras aplicaciones.

## Referencias
- [Componentes fundamentales en Android](https://developer.android.com/guide/components/fundamentals)

</div>