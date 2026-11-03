pero explicame las dimensiones javascript e images, porque aparece y que es lo que esta capturando

Recalling how Dynatrace groups static resource requests
Son agrupaciones automáticas de peticiones a ficheros estáticos, no endpoints de tu aplicación.

Por qué aparecen: Dynatrace nombra cada petición con una regla. Para las llamadas a un servicio con una ruta funcional (/facturasspp2), el nombre es esa ruta. Pero un portal web sirve cientos de ficheros distintos (app.js, logo.png, iconos.svg...), y listarlos uno a uno llenaría las tablas de ruido. Por eso agrupa por tipo de recurso: todo lo que son scripts va a JavaScript y todo lo que son imágenes va a Images. Es lo que se llama regla de nombrado de peticiones (request naming). No puedo asegurarte cuáles son exactamente las reglas de tu entorno; puedes comprobarlo en Settings > Server-side service monitoring > Request naming.

Qué captura: solo el hecho de que alguien pidió un fichero de ese tipo a Apache, con su recuento y su tiempo de respuesta. No guarda el contenido ni el nombre del fichero en la tabla. Cada petición cuenta como 1, sea un icono de 2 KB o una librería de 500 KB.

Por qué hay tantas (36 M JS, 13 M imágenes): cada vez que alguien abre o navega por una pantalla del portal de proveedores, el navegador descarga varios scripts e imágenes, y eso multiplica el número de peticiones por cada acción de usuario. Por eso el volumen es muy superior al de las facturas.

Detalle que lo confirma: las dos filas están solo en proveedores.face.gob.es (Apache) y no tienen pareja en PHP. Apache sirve los ficheros estáticos directamente, sin pasarlos al pool PHP-FPM. En cambio /facturasspp2 o /facturasrcf2, que sí ejecutan lógica, aparecen en Apache y en PHP, como vimos.

Para tu caso: son ruido. No tienen que ver con el envío de facturas ni con el 413 del proveedor, que viene por el servicio web (webservice.face.gob.es). Si quieres limpiar la vista, añade en el filtro Request name que no sea “JavaScript” ni “Images”, o filtra directamente por el servicio webservice.face.gob.es:443.

