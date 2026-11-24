-Requerimientos

# Requerimientos Funcionales

A continuación se listan los requerimientos Funcionales del Proyecto UNITIK (Sistema Integrador OSS/BSS).

| Identificador de Historia | Nombre de la historia |
|---------------------------|-----------------------|
| [HU001](https://github.com/Andres8525/Unitik_Cob/wiki/HU001-Autenticaci%C3%B3n-Segura-Multi%E2%80%90rol-(Login)) | Autenticación Segura Multi-rol (Login) |
| [HU002](https://github.com/Andres8525/Unitik_Cob/wiki/HU002-Cierre-de-Sesi%C3%B3n-y-Control-de-Inactividad-(Logout)) | Cierre de Sesión y Control de Inactividad (Logout) |
| [HU003](https://github.com/Andres8525/Unitik_Cob/wiki/HU003-Gesti%C3%B3n-de-Planes-de-Servicio-y-Tarifas) | Gestión de Planes de Servicio y Tarifas |
| [HU004](https://github.com/Andres8525/Unitik_Cob/wiki/HU004-Configuraci%C3%B3n-de-Pol%C3%ADticas-de-Corte-y-Mora) | Configuración de Políticas de Corte y Mora |
| [HU005](https://github.com/Andres8525/Unitik_Cob/wiki/HU005-Dashboard-y-Facturaci%C3%B3n-Electr%C3%B3nica-(Unitik%E2%80%90Cob)) | Dashboard y Facturación Electrónica (Unitik-Cob) |
| [HU006](https://github.com/Andres8525/Unitik_Cob/wiki/HU006-Portal-Web-de-Autogesti%C3%B3n-del-Cliente) | Portal Web de Autogestión del Cliente |
| [HU007](https://github.com/Andres8525/Unitik_Cob/wiki/HU007-Reporte-de-Pagos-Digitales-(Nequi-Transferencia)) | Reporte de Pagos Digitales (Nequi/Transferencia) |
| [HU008](https://github.com/Andres8525/Unitik_Cob/wiki/HU008-Sistema-Omnicanal-de-Notificaciones) | Sistema Omnicanal de Notificaciones |
| [HU009](https://github.com/Andres8525/Unitik_Cob/wiki/HU009-Integraci%C3%B3n-con-RouterBoard-(Reconexi%C3%B3n-Autom%C3%A1tica)) | Integración con RouterBoard (Reconexión Automática) |
| [HU010](https://github.com/Andres8525/Unitik_Cob/wiki/HU010-Registro-de-Instalaciones-y-Novedades-de-Red) | Registro de Instalaciones y Novedades de Red |
| [HU011](https://github.com/Andres8525/Unitik_Cob/wiki/HU011-Recepci%C3%B3n-y-Legalizaci%C3%B3n-de-Pagos-F%C3%ADsicos) | Recepción y Legalización de Pagos Físicos |

## Requerimientos No Funcionales

A continuación se encuentran los requerimientos no funcionales que requiere el sistema:

1. **Seguridad:** La comunicación entre cliente y servidor debe estar cifrada usando HTTPS. Las contraseñas deben estar encriptadas con bcrypt y las sesiones manejadas mediante JWT.
2. **Usabilidad:** La interfaz (React) debe ser intuitiva y responsiva, permitiendo al cliente reportar pagos y ver sus facturas desde dispositivos móviles de forma ágil.
3. **Rendimiento:** Las consultas al servidor y la carga del portal web deben reflejarse con un retardo máximo de 3 segundos, considerando las intermitencias de conexión en zonas rurales.
4. **Escalabilidad:** El sistema debe soportar el crecimiento de la base de clientes del ISP simultáneamente, utilizando Node.js y procesamiento en segundo plano con Redis/BullMQ sin degradar el rendimiento.
5. **Disponibilidad:** La validación de pagos y la comunicación automática con el RouterBoard deben garantizarse en tiempo real para no retrasar las reconexiones de los usuarios.
6. **Mantenibilidad:** Las actualizaciones del sistema no deben impactar el enrutamiento de red local ni cortar el servicio de internet en curso de los usuarios activos.
7. **Compatibilidad:** El sistema debe integrarse nativamente mediante API/Scripts (node-routeros) con los equipos MikroTik RouterOS de la infraestructura del ISP.
8. **Accesibilidad:** El sistema debe cumplir con estándares básicos de accesibilidad para asegurar que todo tipo de usuarios en el municipio de Cumbitara puedan utilizar el portal de autogestión.

### Vistas del Proyecto

La arquitectura de Unitik-Cob es un **monolito modular**: una aplicación web en React y una sola API en NestJS organizada por módulos, con colas para el trabajo en segundo plano y un módulo que se comunica con la RouterBoard MikroTik. Se documenta con cuatro vistas; cada una responde una pregunta distinta y usa el diagrama que le corresponde:

| Vista | Pregunta que responde | Diagrama |
|---|---|---|
| Vista de contexto | ¿Quién usa el sistema y con qué sistemas externos se comunica? | Diagrama de contexto |
| Vista funcional | ¿De qué componentes se compone el software y cómo se comunican? | Diagrama de componentes |
| Vista lógica | ¿Qué información maneja el sistema y cómo se relaciona? | Diagrama de clases |
| Vista de despliegue | ¿Dónde y cómo se ejecuta el sistema? | Diagrama de despliegue |

En los diagramas, los elementos con **borde continuo** están en uso y los de **borde punteado** son servicios externos que se integrarán en la Fase 4 (Transición), en este caso los servicios de mensajería.

> **Fuera del alcance:** el proyecto no incluye pagos en línea con pasarela ni facturación electrónica ante la DIAN. Los pagos se registran en efectivo por el cajero o por Nequi y transferencia con comprobante, y las facturas se generan en el sistema en PDF.

# Vista de Contexto
![Diagrama de Contexto](https://raw.githubusercontent.com/Andres8525/Unitik_Cob/main/assets/Diagrama_Contexto.png)

El diagrama de contexto muestra el Sistema Integrador Unitik-Cob (el OSS/BSS de UNITIK) como una caja negra, las cuatro personas que lo usan y los sistemas externos con los que intercambia información. No muestra cómo está construido por dentro.

- **Administrador:** configura planes, mora, descuentos y políticas, y valida los comprobantes de pago. Recibe el dashboard, las métricas, la auditoría y las alertas de mora.
- **Cliente / Suscriptor:** reporta pagos con comprobante, consulta sus facturas y abre tickets. Recibe sus facturas en PDF y el estado de su servicio.
- **Corresponsal (cajero):** registra los pagos en efectivo y entrega el comprobante de recaudo.
- **Personal técnico:** recibe órdenes de instalación y alertas cuando una reconexión automática falla. Registra actas de instalación, equipos (MAC/IP), novedades y tickets.
- **RouterBoard MikroTik (sistema externo):** recibe los comandos de suspensión y reconexión por la API de RouterOS y devuelve el resultado y el estado de conexión.
- **Servicios de mensajería (sistema externo):** WhatsApp, SMS y correo electrónico, para enviar al cliente recordatorios y avisos de suspensión y reconexión.

# Vista Funcional
![Diagrama de Componentes](https://raw.githubusercontent.com/Andres8525/Unitik_Cob/main/assets/Diagrama_Componentes.png)

El diagrama de componentes abre la caja del diagrama de contexto y muestra el software organizado en capas:

- **Capa de presentación (React 18, Vite y Tailwind CSS):** un panel distinto para cada rol: administrador, técnico, cajero y portal del cliente.
- **Nginx:** es el punto de acceso; sirve la aplicación web y redirige las peticiones `/api` hacia el backend.
- **Capa de lógica de negocio (API NestJS 10 sobre Node.js 20):**
  - *Componentes transversales:* seguridad por roles con JWT, auditoría de las acciones críticas (`audit_log`, que solo agrega registros), las cuatro políticas de Gobernanza de TI de ISO/IEC 38500 y la configuración de parámetros del negocio.
  - *Módulos de dominio:* caja, usuarios, clientes y suscripciones, planes, facturación, pagos, promesas de pago, instalaciones y tickets, notificaciones y reportes.
  - *Módulo de red:* cuando se valida un pago, el módulo de pagos emite el evento `payment.validated`; el módulo de red lo recibe, encola la reconexión y el worker la ejecuta en la RouterBoard mediante `MikrotikService`.
- **Capa de procesamiento asíncrono (BullMQ):** la cola `network-actions` (reconectar, suspender y cambiar de plan) reintenta a los 1, 5, 15, 30 y 60 minutos si la RouterBoard no responde, y no repite la reconexión de un mismo pago. También están las tareas programadas de facturación mensual, suspensión por mora y recordatorios.
- **Capa de persistencia:** PostgreSQL 16 guarda los datos del negocio, la auditoría y las métricas; Redis 7 guarda las colas, que se conservan aunque el servidor se reinicie.

Las pantallas nunca se comunican directamente con la RouterBoard: toda acción de red pasa por la API, la cola y el módulo de red.

# Vista Lógica
![Diagrama de Clases](https://raw.githubusercontent.com/Andres8525/Unitik_Cob/main/assets/Diagrama_Clases.png)

El diagrama de clases muestra las entidades del modelo de datos, con sus atributos principales y sus relaciones. Cada clase lleva el nombre en español y, entre paréntesis, el nombre del modelo en `schema.prisma`.

- **Usuario (User):** cuenta de acceso con su rol: administrador, técnico, cajero o cliente.
- **Cliente (Client):** suscriptor del ISP, con su código, dirección, tipo de servicio, modalidad de pago y estado.
- **Suscripción (Subscription):** relaciona al cliente con un plan y define el día de corte y el estado.
- **Plan (Plan):** oferta comercial con tipo de servicio, velocidad, valor mensual y si incluye televisión.
- **Factura (Invoice):** cobro de un periodo con subtotal, intereses, descuentos, total, fechas y estado.
- **Pago (Payment):** abono a una factura con valor, método (efectivo, Nequi, transferencia o Daviplata), comprobante, estado de validación y quién lo validó.
- **Promesa de pago (PaymentPromise):** plazo adicional aprobado para pagar una factura.
- **Dispositivo de red (NetworkDevice):** la RouterBoard MikroTik u otro equipo administrado por API.
- **Acceso de red (NetworkAccess):** acceso del cliente en un dispositivo: usuario PPPoE, IP asignada y si está habilitado.
- **Ticket, Acta de instalación, Notificación:** soporte, instalaciones realizadas por los técnicos y mensajes enviados.
- **Registro de auditoría (AuditLog), Configuración del sistema (SystemConfig) y Métrica operacional (OperationalMetric):** apoyan la Gobernanza de TI con trazabilidad, parámetros configurables e indicadores como el tiempo de reconexión.

# Vista de Despliegue
![Diagrama de Despliegue](https://raw.githubusercontent.com/Andres8525/Unitik_Cob/main/assets/Diagrama_Despliegue.png)

El diagrama de despliegue muestra dónde se ejecuta cada parte del sistema, según el archivo `docker-compose.prod.yml`:

- **Usuarios:** entran desde un navegador o un teléfono móvil por HTTPS.
- **Servidor de UNITIK (local o VPS) con Docker Compose:**
  - **web:** Nginx con la aplicación React; es el único contenedor expuesto.
  - **api:** NestJS en el puerto interno 3000; también ejecuta las colas y las tareas programadas.
  - **postgres:** PostgreSQL 16, la base de datos principal.
  - **redis:** Redis 7, para las colas.
  - **backup:** copia de la base de datos todos los días a las 02:00 y la conserva 14 días.
- **Red del ISP en Cumbitara:** la API se conecta a la RouterBoard MikroTik por la API de RouterOS (TCP 8728), y la RouterBoard controla los radioenlaces, las antenas y los equipos de fibra óptica.
- **Internet:** servicios de mensajería para las notificaciones.
- **GitHub Actions:** revisa y construye el proyecto en cada cambio; el despliegue automático al servidor queda para la Fase 4.