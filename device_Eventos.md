# Clase device

### Eventos



>Todos las funciones que manejan los eventos de esta clase reciben dos parámetros: 
  
>  _sender_: el objeto del tipo _device_ que disparó el evento.

>  _e_: un objeto del tipo _deviceEventArgs_.




**Publicos**


`onDigitalWrite`:

Se dispara cuando se ejecuta la función _apply()_ sobre un mensaje cuya acción indica escribir un pin digital.

`onAnalogWrite`:

Se dispara cuando se ejecuta la función _apply()_ sobre un mensaje cuya acción indica escribir un pin análogo.

`onDigitalRead`:

Se dispara cuando se ejecuta la función _apply()_ sobre un mensaje cuya acción indica leer un pin digital.

`onAnalogRead`:

Se dispara cuando se ejecuta la función _apply()_ sobre un mensaje cuya acción indica leer un pin análogo.