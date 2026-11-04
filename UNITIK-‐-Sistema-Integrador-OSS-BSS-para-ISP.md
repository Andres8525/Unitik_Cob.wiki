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

# Vista de Contexto
![Diagrama de Contexto](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/Diagrama_Contexto.jpeg)
En el anterior diagrama se evidencia la usabilidad que le dan los actores (Cliente, Administrador, Técnico, Cajero) y cómo interactúan con el Sistema Integrador UNITIK, así como la conexión externa con la Infraestructura MikroTik.

# Vista Funcional
![Diagrama de Componentes](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/Diagrama_Componentes.jpeg)
En el anterior diagrama se valida:
- **Frontend Web (React):** El usuario usa la plataforma SPA para interactuar (Portal y Dashboard).
- **Backend API (NestJS):** Recibe las peticiones, aplica reglas de negocio y hace el trabajo pesado.
- **Base de Datos:** Guarda todo (clientes, facturas, planes).
- **Módulo de Red:** Se encarga de la comunicación directa con el MikroTik.
- **Módulo de Colas (Redis):** Gestiona los trabajos asíncronos y notificaciones masivas.

# Vista Lógica
![Diagrama de Clases](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/Diagrama_Clases.svg)
Explicación de cada clase principal:
- **ClienteModelo:** Representa al suscriptor del ISP, con sus datos de contacto y dirección.
- **PlanInternet:** Contiene las características del servicio (Megas, precio mensual, tipo de conexión).
- **ServicioContratado:** Relaciona al cliente con el plan y el equipo físico asignado (IP/MAC).
- **FacturaModelo y PagoModelo:** Entidades encargadas de gestionar la cartera, fechas de vencimiento y métodos de pago.
- **EquipoMikroTik:** Representa la infraestructura de red física a la que se conecta el sistema.


# Vista de Despliegue
![Diagrama de Despliegue](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/Diagrama_despliegue.jpeg)
Se agrega el diagrama de despliegue donde se evidencia que el sistema está contenerizado con Docker (Nginx, Node, Redis) y se especifica que la base principal de datos es **PostgreSQL**.