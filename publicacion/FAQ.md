Esta página está dedicada a preguntas frecuentes sobre la publicación de eventos en el caso de uso 9.

---

#### Preguntas frecuentes

**Q:** *¿Cómo debo de enviar los estados del evento según su tipo?*

**A:** La operativa que se espera es la siguiente:

- El VAC inicia el proceso y comienza el envío del tipo “VAC en camino” (id 1) periódicamente cada 10 segundos como máximo hasta llegar al lugar de la asistencia

- Una vez comienza la asistencia, se envía el tipo “VAC en intervención” (id 2) periódicamente cada 100 segundos como máximo

- Por último, una vez finaliza la asistencia se envía **un único evento** con tipo “VAC Fin Intervención” (id 3). De esta manera, se da por finalizado el evento

---

**Q:** *Uno de los requisitos es que la posición proporcionada por el GPS no debe tener un error mayor a 5 metros. ¿Qué sucede si mi dispositivo da un error mayor?*

**A:** El error propuesto **es una recomendación**. Se requiere que se envíe la posición **sea cual sea** el error de posicionamiento. Además se ha incluido el campo HDOP para indicar la precisión del rango de error proporcionado por el propio GPS

---

**Q:** *El actionID es un identificador único del evento. ¿Debe ser el mismo durante el envío de todas las actualizaciones de estado de un mismo evento o debe cambiar cada vez que se envía un mensaje con el estado?*

**A:** El actionID debe ser único para cada evento. Entendemos como evento el conjunto de comunicaciones que se envían desde que el VAC acepta la asistencia al vehículo accidentado y que incluye los tres estados (camino, intervención y fin intervención)

---

**Q:** *Hay dos tipos de baliza: móvil y vehículo. ¿Si uso un móvil para las comunicaciones con la plataforma pero está dentro de un vehículo, que beaconTypeId tengo que enviar?*

**A:** El beaconTypeID indica el tipo de baliza que se usa en las comunicaciones con la plataforma, por lo que en este caso se debe identificar que es un móvil y no un vehículo quien está mandando los eventos
