<div align="justify">

<div align="center">
  <img src="https://www.anysoftwaretools.com/wp-content/uploads/android-developer.png" width="500px" >
</div>

  El fin de esta entrada es comprender la importancia de mejorar nuestro código en la fase de desarrollo.

  Todo esto conlleva la __reducción, la ofuscación, y el trabajo con pruebas unitarias en nuestro código y la elección de nuestra estructura de paquetes adecuada__.

  - ___Reducción de código (o eliminación de código obsoleto)___: Detecta y quita de forma segura de tu app las clases, los campos, los métodos y los atributos que no se usan, y sus dependencias de biblioteca (lo que la convierte en una herramienta útil para evitar sobrepasar el límite de referencia de 64,000). Por ejemplo, si usas solo unas pocas API de una dependencia de biblioteca, la reducción puede identificar y quitar solo el código de biblioteca que tu app no usa. 
  - ___Reducción de recursos___: Quita los recursos que no se usan de tu aplicación empaquetada, incluidos los que no se usan en las dependencias de la biblioteca de tu app. Funciona junto con la reducción de código, de modo que cuando se quite el código que no se usa, también se puedan quitar de forma segura los recursos a los que ya no se haga referencia.
  - ___Ofuscación___: Acorta el nombre de las clases y los miembros, lo que genera archivos DEX de menor tamaño.
  - ___Optimización___: Inspecciona y vuelve a escribir el código para reducir aún más el tamaño de los archivos __DEX__ de tu app.
  - ___Correcto Funcionamiento:___
  Se debe de comprobar el correcto funcionamiento de nuestra aplicación a través de __test unitario y de integración__, _con el fin de cubrir todos nuestros casos de uso_.
  
  
  
## Referencias
  - [Trabajar con Test en Android](https://developer.android.com/studio/test?hl=es).
  - [Jacoco - Análisis de Código]().
  - [Optimización de recusos en Android](https://developer.android.com/studio/build/shrink-code?hl=es).

</div>