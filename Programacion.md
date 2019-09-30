El sistema está compuesto por un solo archivo Main.java, que es en donde está toda la logica del programa. El programa hace uso de las librerías facebook4j (https://facebook4j.github.io/en/index.html) que facilita la conexión con la api de facebook desde nuestro programa.
<br><br>
Main: Es la clase principal, contiene todos los métodos y la lógica para el funcionamiento del programa.<br>
facebook4j-core-2.4.13.jar: Es la librería con la que realizamos las transacciones entre nuestra aplicación y el sistema de facebook.<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Se realiza el uso de los siguientes métodos:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- getHome(): Obtiene las publicaciones de tu muro.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- getFeed(): Obtiene las noticias publicadas en tu muro.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- postStatusMessage(): Publica un mensaje en tu muro.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- postLink: Publica un link con un mensaje en tu muro.<br><br>
log4j-api-2.12.1.jar: Esta libreria nos ayuda a generar un log para obtener los movimientos en el sistema y la captura de errores en un archivo .log.<br>
