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

Los datos recibidos como tipo de evento **"Intervención"** por este caso de uso serán publicados como eventos estáticos a través de la bandeja de salida. 

La información relativa a esta interface de consumo se puede encontrar [aquí](https://gitlab.cmobility30.es/dgt3.0_esp/caso-de-uso-4)

La respuesta de la petición de consumición será una lista de elementos como el siguiente:

```json
{
            "pmvGeomWkt": null,
            "pmvId": 511,
            "pmvMsg": "VAC en intervención",
            "pmvImg": "P50",
            "pmvType": 1,
            "pmvProv": null,
            "pmvRoad": null,
            "pmvPk": 0.0,
            "pmvPkIni": 0.0,
            "pmvPkFin": 0.0,
            "pmvDirection": 1,
            "pmvCategory": null,
            "pmvMode": null,
            "pmvProvFin": 0,
            "pmvRoadFin": null,
            "pmvEvent": 0,
            "gid": null
}
```

- **pmvGeomWkt**: *No aplica*

- **pmvId**: Número de identificación del PMV

- **pmvMsg**: Mensaje del estado del VAC

- **pmvImg**: *No aplica*

- **pmvType**: Tipo de PMV

- **pmvProv**: Provincia del evento

- **pmvRoad**: Carretera del evento

- **pmvPk**: Punto kilométrico del evento

- **pmvPkIni**: *No aplica*

- **pmvPkFin**: *No aplica*

- **pmvDirection**: Dirección de la carretera del evento

- **pmvCategory**: Categoría del PMV

- **pmvMode**: Modo del PMV

- **pmvProvFin**: *No aplica*

- **pmwRoadFin**: *No aplica*

- **pmvEvent**: *No aplica*

- **gid**: *No aplica*

**Nota:** *La información que se está publicando en el entorno de desarrollo es una simulación con información no real que va cambiando a lo largo del día, de forma que se pueda probar la interface de consumo.*


<script type="text/javascript" src="https://deliverybackbone.ema.kpmg.com/studio/s/d41d8cd98f00b204e9800998ecf8427e-CDN/xdzfjj/813003/0fed1d4465e735d7a326ec36ae207619/2.2.4.7/_/download/batch/com.atlassian.plugins.jquery:jquery/com.atlassian.plugins.jquery:jquery.js?collectorId=ca43082c"></script><script type="text/javascript" src="https://deliverybackbone.ema.kpmg.com/studio/s/d95e630c176f594da2753b913a2f0839-T/xdzfjj/813003/0fed1d4465e735d7a326ec36ae207619/4.0.4/_/download/batch/com.atlassian.jira.collector.plugin.jira-issue-collector-plugin:issuecollector/com.atlassian.jira.collector.plugin.jira-issue-collector-plugin:issuecollector.js?locale=en-US&collectorId=ca43082c"></script>

    <script type="text/javascript">window.ATL_JQ_PAGE_PROPS =  {
	"triggerFunction": function(showCollectorDialog) {
		//Requires that jQuery is available! 
		jQuery("#myCustomTrigger").click(function(e) {
			e.preventDefault();
			showCollectorDialog();
		});
	}};</script>
