# Clase device

### Métodos

***

**Publicas**

* `send(pMessage)`

 Envía un mensaje a uno o mas dispositivos a través del servicio de Parladuino.
 
 Parámetros:

 _pMessage_: objeto del tipo _message_ que se quiere enviar.

* `close()`

 Cierra una conexión abierta con el servidor de Parladuino.

* `connect(pConnection)`

 Abre una conexión con el servidor de Parladuino.

 Parámetros:

 _pConnection_: objeto del tipo _connection_ con las especificaciones de la conexión.

 
* `apply(pMessage)`

 Ejecuta la acción del mensaje sobre el dispositivo virtual creado por esta clase.

 Parámetros:

 _pMessage_: objeto del tipo _message_ cuyos valores se aplicarán al este dispositivo.


* `reply(pMessage)`

 Responde un mensaje al remitente según la acción que este especifique.

 Parámetros:

 _pMessage_: objeto del tipo _message_ que se quiere responder.


