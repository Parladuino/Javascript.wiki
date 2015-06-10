# Clase connection

### Eventos



>Todos las funciones que manejan los eventos de esta clase reciben dos parámetros: 
  
>  _sender_: el objeto del tipo _connection_ que disparó el evento.

>  _e_: un objeto del tipo _connectionEventArgs_.




**Publicos**

`onOpen`:

Se dispara cuando el WebSocket establece una nueva conexión con el servidor de Parladuino, o se restablece la conexión luego de una caída.

`onMessage`:

Se dispara con la llegada de un mensaje de otro dispositivo.

`onConnectionMessage`:

Se dispara con la llegada de un mensaje de nueva conexión de otro dispositivo.

`onError`:

Se dispara cuando el WebSocket no puede establecer conexión con el servidor de Parladuino.

`onClose`:

Se dispara cuando el WebSocket cierra la conexión con el servidor de Parladuino.

`onCredentialError`:

Se dispara cuando no se puede obtener credenciales del servidor de Parladuino.

