# Consulta y seguimiento de facturas
<details>
<summary><b>Preguntas frecuentes</b></summary>

Para consultar las facturas emitidas a través de **FACe**, debes acceder a la opción **"Consultar facturas"** dentro del menú de **Gestión de facturas**

A continuación se detallan los aspectos clave de la consulta y el seguimiento:

1. **Visualización inicial:** Al ingresar, el portal muestra por defecto un listado de las facturas en formato de tabla con **5 registros por página**, teniendo la opción de cambiar la vista a formato de lista.
2. **Buscador simple y avanzado:**
     * Puedes realizar una búsqueda rápida o pulsar el botón **"Filtros"** para abrir el **buscador avanzado** y combinar distintos criterios (fechas, estado, unidad tramitadora, etc.).
     * El sistema mantiene el resultado de la búsqueda guardado aun cuando te desplaces a otros módulos del portal[3].
3. **Detalle de la factura:** Al pulsar sobre **"Ver Detalle"** en una factura específica, podrás consultar[4]:
     * **Datos identificativos:** Número de registro (REC/REGAGE), serie/número, importe y fecha de registro[4].
     * **Destinatario y unidades:** NIF del destinatario y datos de las tres unidades administrativas (Oficina contable, Órgano gestor y Unidad tramitadora).
     * **Estado de la factura:** Identificable fácilmente mediante una leyenda de colores (Registrada, Registrada RCF, En Trámite, Pagada, Rechazada, Anulada)[5].
     * **Otros datos:** Estado de solicitudes de anulación y cesión de crédito (si aplica)[4].
4. **Exportar a CSV:** Puedes descargar un listado en formato `.csv` con todas tus facturas o con los resultados filtrados, siempre que la búsqueda devuelva menos de 3.000 registros[6].
5. **Consulta como representante legal:** Si previamente activaste la casilla para actuar como representante legal, el portal te permitirá filtrar y visualizar tanto tus facturas como las de las empresas o representados asociados a tu NIF

</details>

# Presentación de facturas
<details>
<summary><b>Preguntas frecuentes</b></summary>

## Consultas sobre facturas que no llegan al destinatario
### 1. Uso equivocado del entorno de pruebas para enviar facturas o usuarios que reclaman que sus facturas no llegan a su destino
Buenos días,
 
[Caso A: Una factura] La factura que nos indica ha sido remitida al entorno de PRUEBAS de FACe, es decir, nunca llegará a sus clientes porque no es un entorno productivo.
 
[Caso B: Dos facturas] Las dos facturas que nos indican presentan el mismo problema: han sido remitidas al entorno de PRUEBAS de FACe, es decir, nunca llegarán a sus clientes porque no es un entorno productivo.
 
[Caso C: Múltiples facturas] Todas las facturas que nos indican presentan el mismo problema: han sido remitidas al entorno de PRUEBAS de FACe, es decir, nunca llegarán a sus clientes porque no es un entorno productivo.
 
Esto se puede detectar examinando el Justificante de Registro para la factura y comprobando el firmante que se indica en el pie de página: en las facturas remitidas al entorno de pruebas el firmante es "SELLO ENTIDAD SGAD PRUEBAS", mientras que en las facturas remitidas al entorno de producción el firmante es "SELLO ELECTRONICO DE LA SGAD".
 
Deberán volver a remitir las facturas a través del entorno de Producción del Portal de Proveedores de FACe en la siguiente URL: https://proveedores.face.gob.es/
 
La página https://se-proveedores.face.gob.es/ es el entorno de pruebas. Las facturas remitidas a través de ese portal no son recibidas por sus destinatarios. No se ha de confundir con el entorno real de producción del Portal de Proveedores de FACe, que se encuentra en la siguiente URL: https://proveedores.face.gob.es/
 
Reciba un cordial saludo.

Centro de Servicios - Agencia Estatal de Administración Digital

</details>

# Validación de los datos de la factura
<details>
<summary><b>Preguntas frecuentes</b></summary>

## Error de validación en los códigos DIR 
### Ejemplo 1
`* Los datos de la oficina contable no son correctos` <br>
`* Los datos del órgano gestor no son correctos` <br>
`* Los datos de la unidad tramitadora no son correctos`

El manual de N1 solo indica que se ha de solicitar la factura que da problemas en xml, no especifica los pasos a seguir cuando el usuario recibe ese error en la validación.

La busqueda de tickets similares muchos tienen soluciones genéricas que no aportan y en algunas otras se indica:
* Espacios en las etiquetas XML 
* Códigos DIR no incluidos en el XML

Los pasos lógicos para comprobar los códigos:

- Mirar en el directorio DIR3 si existen y si están activos.
- Búsqueda de relaciones en la web de proveedores.

## En respuesta a temas de validación de datos de la factura

Buenos días,

Para poder analizar la incidencia y ayudarle a resolverla, necesitamos que nos facilite la siguiente información:

- Si operan directamente vía web: URL a través de la cual intenta acceder a la plataforma.
- Si operan a través de un programa: Nombre y versión del programa en el que se produce el error.
- Factura (fichero XML) con la que se produce la incidencia.
- Ejemplo de factura (fichero XML) lo más similar posible con la que no se produce la incidencia.
- Justificante de presentación de la factura que incluya el Código Seguro de Verificación (CSV)

Le rogamos que adjunte toda la documentación y los ficheros necesarios a esta incidencia. Asimismo, no dude en proporcionarnos cualquier información adicional que considere relevante, ya que cuantos más detalles dispongamos, más ágil y preciso será el análisis del problema.

Gracias de antemano por su colaboración.

## En respuesta a consultas relacionadas con el tamaño de los archivos adjuntos

Buenos días.

Le indicamos que en el entorno de Producción de FACe el tamaño total de la factura, incluyendo los anexos, no pueden superar los 8 MB de tamaño. El número límite de archivos anexos es de 5, éstos deben estar en formato .pdf o .html y de forma individual, cada anexo no puede ocupar más de 2MB. Estas condiciones se dan también para peticiones WS, teniendo en cuenta que también forma parte del límite de tamaño lo que ocupe la propia petición enviada.

Gracias.

## En respuesta a cuestiones de elaboración de facturas con el programa Facturae

El soporte técnico a la aplicación Facturae de generación de facturas electrónicas ha dejado de prestarse. Desde FACe únicamente se atienden incidencias de remisión y consulta de facturas, no se atienden cuestiones de generación de facturas electrónicas o de problemas relacionados con Facturae. Si tiene necesidad de remitir una factura a la administración pública y no sabe cómo hacerlo, en el siguiente [enlace](https://face.gob.es/es/proveedores-servicios) puede encontrar un listado de empresas de servicios de facturación que ya están conectadas con FACe. En dicho listado se informa de los diferentes servicios que ofrecen cada una de ellas y si éstos son gratuitos o de pago.

Un saludo
</details>

# Notificaciones y correos
<details>
<summary><b>Preguntas frecuentes</b></summary>

## En respuesta a incidencias de recepcion masiva de correos

Recepción de correos electrónicos repetidos de cambio de estado de facturas.

Buenos días

Hemos revisado la información facilitada y para poder analizar la incidencia necesitamos que nos indiquen los números de registro de las dos facturas afectadas y el correo electrónico en el que están recibiendo las notificaciones.

Asimismo les agradeceríamos que nos confirmaran desde cuándo se produce esta situación y que adjunten un ejemplo completo de alguno de los correos recibidos.

* Número de registro FACe o REGAGE de las dos facturas afectadas.
* Correo electrónico donde reciben las notificaciones.
* Fecha aproximada de inicio del problema.
* Ejemplo de alguno de los correos recibidos incluyendo cabeceras si es posible.
* Confirmación de si existen más usuarios afectados en la misma organización.

Una vez dispongamos de esta información podremos revisar el caso y trasladarlo al equipo correspondiente para su análisis.



Saludos.
</details>

# Entidades locales
<details>
<summary><b>Preguntas frecuentes</b></summary>

## Solicitudes alta o modificación de permisos sobre la unidad

Se recibe una incidencia en la que nos solicitan la creación o modificación de usuarios, usuario o administrador, no administrador global en convenio, de una unidad.

Los usuarios que solicitan permisos en unidades DIR para el portal de Organismos deben estar dados de alta en Autentica, además, deberán aportar la documentación que sustente dicha solicitud (acta de toma de posesión o documento firmado electrónicamente por la máxima autoridad de la unidad solicitando expresamente los permisos para dicha persona en esa unidad).

## Solicitudes de renovación de certificados

Buenos días, En esta nueva versión de FACe ya no es necesario poner incidencia para poder actualizar los certificados de los RCF. En el portal de integradores (https://integradores.face.gob.es/inicio) los administradores globales o el certificado de la propia entidad, podrán gestionar de manera autónoma el perfil del RCF, asociar o desasociar certificados y gestionar autorizados del perfil. Les recomendamos que se loguen con un certificado de la entidad la primera vez y nombren diferentes autorizados de perfil.

Un saludo

## Apertura de incidencias sin autenticar

Buenos días: 

Cualquier incidencia o solicitud proveniente de organismos oficiales adheridos a FACe al entrar en el portal de soporte "https://servicios.administraciondigital.gob.es/index.html" se debe de elegir la opción "Acceso autenticado" para así poder identificar al usuario que está solicitando algo o reportando un error. 

Por favor, abra una nueva incidencia autenticándose previamente. 

Disculpe las molestias.
</details>

