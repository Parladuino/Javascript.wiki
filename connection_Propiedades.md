# Clase connection

### Propiedades

***

**Publicas**

`publicKey` _String(40)_

Clave pública que identifica al usuario de Parladuino como propietario del dispositivo que se esta conectando.
Se obtiene creando una cuenta en Parladuino.


`privateKey` _String(40)_

Clave privada o password correspondiente a la _publicKey_ del usuario de Parladuino. Se obtiene creando una cuenta en Parladuino.


`ID` _String(8)_:

Identificador único dentro de los dispositivos del usuario. Este lo crea como referencia para enviar mensajes a un dispositivo en particular.

`group` _String(8)_

Nombre del grupo en el cual se incluye el dispositivo que se esta conectando. Este nombre es creado por el usuario para agrupar dispositivos, y poder enviar mensajes a varios dispositivos a la vez.

`autoconnect` _boolean_

Si su valor es _true_ se restablecerá la conexión automaticamente en caso de corte con el servidor de Parladuino. Las características de la re-conexión serán las de la conexión inicial.