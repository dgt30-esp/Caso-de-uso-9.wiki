El **caso de uso 9** está dedicado a la información relativa a la ubicación de grúas en tiempo real. 

Es una interfaz para poder recibir la información enviada por los distintos operadores de grúas con la información de geoposicionamiento dinámico del vehículo y los estados durante la operación de auxilio. Esta información será procesada y se generarán eventos informativos que serán publicados por la bandeja de salida, para que terceros que se conecten y puedan facilitar la información a sus usuarios.

La plataforma cuenta con dos funcionalidades diferenciadas para la **publicación (envío)** y para la **suscripción (recepción)** de información. La primera es a través de una API REST y la segunda a través de un servicio MQTT en tiempo real.

Tanto la funcionalidad de publicación como de suscripción requieren de certificados de acceso distintos que deben ser solicitados y suministrados por DGT 3.0. Estos certificados, de no haber sido solicitados ya, se deberán solicitar a *[soporte@cmobility30.es](mailto:soporte@cmobility30.es)*.

A continuación se muestran las URLs con las que se accede a cada funcionalidad:

| Modo        | URL                                        | Descripción                                                                                   |
| ----------- | ------------------------------------------ | --------------------------------------------------------------------------------------------- |
| Publicación | https://use-case-9-dev.cmobility30.es:8443 | Actual endpoint del entorno de desarrollo que será **deshabilitado** a partir del 26 de julio |
| Publicación | https://pre.cmobility30.es/use-case-9      | Endpoint del entorno de integración de clientes para la publicación                           |
| Suscripción | mqtt://mqtt.pre.cmobility30.es:8883        | Endpoint del entorno de integración para la suscripción                                       |

A continuación se describen las dos funcionalidades.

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