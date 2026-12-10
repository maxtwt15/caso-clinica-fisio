<p align="center">
  <img src="./portada.svg" width="100%" alt="Caso: clínica de fisioterapia. Cuatro iconos en puntos blancos sobre negro: mensaje, agenda, cobro y medición.">
</p>

Una clínica de fisioterapia y podología atendía todo a mano: los chats de WhatsApp, la agenda, los anticipos y los anuncios. Construí el sistema que une esas piezas, desde el primer mensaje hasta la persona atendida.

> Este repo es una vitrina: no tiene código. Las capturas son de la demo local con una clínica de ejemplo, **Clínica Aurora (ficticia)**: personal, pacientes, teléfonos y precios.
>
> Todos los datos son inventados.

## El problema

- **Chats contestados a mano.** Cada pregunta de precio u horario esperaba a que alguien tuviera el celular libre.
- **Agenda y cobros en hojas sueltas.** Los anticipos se revisaban foto por foto y nadie sabía qué faltaba validar.
- **Anuncios sin citas pagadas.** Se medían clics y mensajes, no cuántas personas llegaban y pagaban.

## Qué construí

- **Agente de WhatsApp con IA.** Responde precios, horarios y dudas frecuentes, agenda y pasa a una persona lo que no le toca.
- **Panel CRM por rol.** Dueños, recepción y fisios ven solo lo suyo: pendientes del día, agenda, chats y seguimiento de pacientes.
- **Cobros y anticipos.** El comprobante se valida en un clic y la cita pasa a agendada; también incluye corte de caja.
- **Reportes.** Ingresos por semana y por línea, inasistencias y cuántos leads agendaron, con costo por cita de los anuncios.

## Cómo se conecta

```mermaid
flowchart LR
  P([Paciente]) -->|WhatsApp| M[Meta · WhatsApp Cloud API]
  M --> A[Agente IA]
  A <--> DB[(Postgres · CRM)]
  A -->|pasa a humano| PN[Panel por rol]
  DB <--> PN
  DB -.->|espejo| C[Google Calendar]
  AD[Anuncios Meta] -.->|costo por cita| DB
```

## Capturas

| Escritorio | Celular |
|---|---|
| **Pendientes de hoy**: lo vencido primero | |
| <img src="capturas/01-pendientes-escritorio.png" width="560" alt="Pendientes de hoy en escritorio"> | <img src="capturas/01-pendientes-celular.png" width="220" alt="Pendientes de hoy en celular"> |
| **Agenda**: día, semana y mes, por fisio | |
| <img src="capturas/02-agenda-escritorio.png" width="560" alt="Agenda del día por fisio en escritorio"> | <img src="capturas/02-agenda-celular.png" width="220" alt="Agenda en celular"> |
| **Chats**: lo que el agente pasó a humano | |
| <img src="capturas/03-chats-escritorio.png" width="560" alt="Chat abierto con su proceso en escritorio"> | <img src="capturas/03-chats-celular.png" width="220" alt="Chats en celular"> |
| **Reportes**: ingresos, inasistencias y leads | |
| <img src="capturas/04-reportes-escritorio.png" width="560" alt="Reportes en escritorio"> | <img src="capturas/04-reportes-celular.png" width="220" alt="Reportes en celular"> |
| **Seguimiento**: a quién le toca volver | |
| <img src="capturas/05-seguimiento-escritorio.png" width="560" alt="Seguimiento de pacientes en escritorio"> | <img src="capturas/05-seguimiento-celular.png" width="220" alt="Seguimiento en celular"> |

## En números

| | |
|---:|---|
| **82** | conversaciones de laboratorio con el agente |
| **+1,200** | verificaciones automáticas en las pruebas del sistema |
| **156** | pantallas auditadas, cada una probada por rol |
| **68** | migraciones de base de datos |

## Stack

Next.js · React · PostgreSQL · n8n · API de WhatsApp Cloud (Meta) · Claude (IA) · Google Calendar · Docker

## Estado

En preparación para lanzamiento en 2027.

<p align="center"><sub>☕ hecho de noche en México</sub></p>
