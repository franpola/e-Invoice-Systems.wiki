```mermaid
flowchart TD
    Inicio([Inicio: Usuario tiene una necesidad]) --> Portal[Acceder al Portal de Soporte]
    Portal --> Buscar{¿Encuentra solución en<br/>Base de Conocimiento?}
    
    Buscar -- Sí --> AutoResuelto([Fin: Resuelto por autoservicio])
    Buscar -- No --> Catalogo[Explorar Catálogo de Servicios]
    
    Catalogo --> Tipo{¿Tipo de solicitud?}
    Tipo -- Servicio estándar --> FormServicio[Completar formulario específico<br/>del servicio]
    Tipo -- Incidencia / Error --> FormIncidente[Completar formulario general<br/>de incidencia]
    
    FormServicio --> Aprobacion{¿Requiere aprobación?}
    Aprobacion -- Sí --> Validar[Enviar a aprobación de responsable]
    Validar --> Aprobado{¿Aprobado?}
    Aprobado -- No --> Rechazado([Fin: Solicitud rechazada])
    Aprobado -- Sí --> Crear
    
    Aprobacion -- No --> Crear
    FormIncidente --> Crear[Crear ticket en el sistema]
    
    Crear --> Asignar[Clasificar prioridad y asignar agente]
    Asignar --> EstadoAbierto[/Estado: Abierto / En progreso/]
    EstadoAbierto --> Revisar[Agente analiza el caso]
    
    Revisar --> Info{¿Falta información<br/>del usuario?}
    Info -- Sí --> PedirInfo[Solicitar datos al usuario]
    PedirInfo --> Esperar[/Estado: En espera/]
    Esperar --> Revisar
    
    Info -- No --> Escalar{¿Requiere escalado<br/>a Nivel 2?}
    Escalar -- Sí --> Reasignar[Escalar a especialista]
    Reasignar --> Revisar
    
    Escalar -- No --> Resolver[Aplicar solución y responder]
    Resolver --> Resuelto[/Estado: Resuelto/]
    Resuelto --> Confirmar{¿Usuario confirma<br/>la solución?}
    
    Confirmar -- No --> EstadoAbierto
    Confirmar -- Sí --> Cerrar[Cerrar ticket y enviar encuesta]
    Cerrar --> Fin([Fin: Ticket Cerrado])
```