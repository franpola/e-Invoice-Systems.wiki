Welcome to the system_analist wiki!

### Incidencia 1560116

Perdida de conectividad con rpae en pre

1. Comprobar que el servidor escucha en el puerto 443

```
Microsoft Telnet> open 10.xxx.xxx.69 443
Connected ^^
```

Esa ip no es la de la máquina si no la vip.

2. Si esa prueba es correcta la siguiente es intentar abrir la página con las URLs de endpoint publicadas.

2.1 Bien desde el navegador o con un curl

Pendiente de ver si se puede abrir la web desde el servidor directamente sin pasar por balanceador o con el resto de URLs disponibles publicadas

