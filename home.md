El **caso de uso 9** está dedicado a la información relativa a la ubicación de grúas en tiempo real. 

Es una interfaz para poder recibir la información enviada por los distintos operadores de grúas con la información de geoposicionamiento dinámico del vehículo y los estados durante la operación de auxilio. Esta información será procesada y se generarán eventos informativos que serán publicados por la bandeja de salida, para que terceros que se conecten y puedan facilitar la información a sus usuarios.

Todas las peticiones que se realicen a la API deben ser enviadas a la
siguiente URL (URL base):

> https://use-case-9-in-dev.cmobility30.es:8443

## Publicación

Este caso de uso dispone de una API REST para la publicación (envío) de los datos por parte de las empresas que así lo deseen. En los siguientes apartados se pueden encontrar los detalles de esta:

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



**Nota:** *La información que se está publicando en el entorno de desarrollo es una simulación con información no real que va cambiando a lo largo del día, de forma que se pueda probar la interface de consumo.*