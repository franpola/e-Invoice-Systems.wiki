![Services](https://github.com/franpola/system_analist/blob/main/110257.png)

### Pregunta

que hace el servicio que esta en la primera fila y en que parte del backend entra en juego

### Respuesta

Esa fila no es un servicio de negocio, es un servicio que Dynatrace detecta por la tecnología de comunicación. Lo que ves es el tramo entre el servidor web y PHP, por un **socket Unix**.

/dev/shm/face.sock es un socket de dominio Unix en memoria compartida (/dev/shm es un tmpfs), así que solo funciona dentro de la misma máquina.
Lo normal en este patrón es que Apache reciba la petición HTTP y se la pase por FastCGI a PHP-FPM a través de ese socket, en lugar de por un puerto TCP.
La segunda fila, PHP on FPM pool poolphp-face::/dev/shm/face.sock, es el pool de PHP-FPM que escucha en ese mismo socket. Es decir, las dos primeras filas son los dos extremos del mismo salto.

Dónde encaja en el backend

```mermaid
flowchart LR
    C["Cliente<br/>(proveedor / administración)"]

    subgraph WEB["Capa web: Apache HTTP Server"]
        A1["proveedores.face.gob.es:443"]
        A2["api.face.gob.es:443"]
        A3["faceb2b.gob.es:443"]
    end

    S[["Socket Unix<br/>/dev/shm/face.sock<br/>(FastCGI)"]]

    subgraph PHP["PHP-FPM"]
        P["Pool poolphp-face"]
        APP["Aplicación PHP 'face'"]
    end

    C -->|HTTPS| A1
    C -->|HTTPS| A2
    C -->|HTTPS| A3
    A1 --> S
    A2 --> S
    A3 --> S
    S --> P
    P --> APP
```

Es decir, entra en juego entre la capa Apache y el código PHP de la aplicación FACe.

Lo que llama la atención en los números

Mediana de 37,7 s, frente a los 61,6 ms del pool PHP-FPM. Es una diferencia enorme para el mismo salto.
51 peticiones/min, frente a 1.090/min en el pool. Esas 51 son solo una parte pequeña del tráfico.
Tasa de fallos del 5,88 %, mucho más alta que en las demás filas (0,092 % en PHP-FPM, 0,012 % y 0 % en Apache).

Mi lectura, que es una hipótesis y no algo que se vea en la captura: este servicio agrupa un subconjunto de peticiones muy lentas, porque la media global del pool es baja. Podrían ser procesos largos, como validar o firmar, llamadas a servicios externos o peticiones que esperan a que haya un worker libre de FPM. Los fallos podrían ser timeouts, ya sea del propio FPM (request_terminate_timeout) o de Apache hacia el socket, pero eso hay que confirmarlo.

Para comprobarlo, en Dynatrace entra en ese servicio y mira el análisis de tiempo de respuesta por método o endpoint. Mira también si hay trazas con tiempo de espera en cola antes de entrar a PHP, y los logs de FPM y de error de Apache en las horas con fallos.