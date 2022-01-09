<div align="justify">

<div align="center">
  <img src="https://miro.medium.com/max/1400/1*-yY0l4XD3kLcZz0rO1sfRA.png" width="500px" >
</div>

</br>

Una fuente de datos es donde se originan los datos, aunque el concepto es sencillo y directo, comprender e identificar una fuente de datos puede ser algo complicado. Las fuentes de datos generalmente están vinculadas a un repositorio como se recomienda en los componentes de la arquitectura de Android y se comunican con las otras capas de la arquitectura limpia a través de ellos. La identificación de una fuente de datos juega un papel crucial en la implementación de una arquitectura limpia de manera efectiva.

## Base datos

  Las bases de datos son los almacenes tradicionales de datos y debería ser obvio que se incluyen como parte de la fuente de datos. Esto podría albergar cualquier mecanismo de recuperación de datos, como controladores de dominio o DAO de estilo antiguo.

## Rest API

  La rest API son uno de los tipos más comunes de fuentes de datos disponibles. Por lo general, tendemos a asociar un repositorio para esto en función del tipo de datos que almacena. Estos solo deberían tratar con la obtención de datos utilizando librerías de terceros.  

Veremos más adelante la descripción y trabajo con cada uno de estas fuentes de datos.

</div>