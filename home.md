El **caso de uso 9** está dedicado a la información relativa a la ubicación de grúas en tiempo real. 

Todas las peticiones que se realicen a la API deben ser enviadas a la
siguiente URL (URL base):

> https://use-case-9-in-dev.cmobility30.es:8443

## Publicación

Para **publicar** información se dispone una API REST:

- Los detalles generales para realizar una petición:

> [General · (cmobility30.es)](https://gitlab.cmobility30.es/dgt3.0_esp/general/-/wikis/home)

- Los detalles de las tablas maestras y datos que pueden componer el evento:

> [Tablas Maestras](publicacion/Tablas-Maestras)

- Información relativa al evento que se debe enviar:

> [Evento](publicacion/Evento)

- Preguntas frecuentes:

> [FAQ](publicacion/FAQ)

## Consumición

Los datos recibidos como tipo de evento "Intervención" por este caso de uso serán publicados como eventos estáticos a través de la bandeja de salida. 

La información relativa a esta interface de consumo se puede encontrar [aquí](https://gitlab.cmobility30.es/dgt3.0_esp/caso-de-uso-4)