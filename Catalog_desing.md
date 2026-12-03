## Ticket classifier on Excel
Columnas E,F y K

`=SI.CONJUNTO(
  SUMA(CONTAR.SI(E5:F5; {"*error*";"*fallo*";"*rechazo*";"*no me deja*";"*no puedo*";"*problema*";"*bloqueo*";"*caído*";"*incidencia*"}))>0; "Incidencia";
  SUMA(CONTAR.SI(E5:F5; {"*alta*";"*baja*";"*consulta*";"*actualizar*";"*cambio*";"*nuevo*";"*nueva*";"*solicitud*";"*contraseña*";"*certificado*";"*información*"}))>0; "Petición de Servicio";
  CONTAR.SI(K5; "*Consulta*")>0; "Petición de Servicio";
  VERDADERO; "Revisar"
)
`

Rellena la ultima columna con lo clasificado segun las palabras clave de la formula de Excel

<img width="1511" height="234" alt="image" src="https://github.com/user-attachments/assets/87bf30ab-b0dd-421d-8ad8-3c4dd9540a72" />

```mermaid
flowchart LR
    id
```
