📖 Documentación Técnica y Backlog - Proyecto UNITIK
Bienvenido a la Wiki oficial del proyecto UNITIK - Sistema Integrador OSS/BSS para ISP Regional. Esta sección documenta la arquitectura del sistema (mediante el modelo C4 y UML) y el backlog de Historias de Usuario que guían el desarrollo de los módulos de software.

🏗️ 1. Arquitectura del Sistema
1.1 Diagrama de Contexto (Nivel 0)
Este diagrama ilustra cómo el sistema central de UNITIK interactúa con los usuarios (clientes, administradores, técnicos, cajeros) y los sistemas externos (MikroTik, pasarelas de notificaciones).

graph TD
    classDef system fill:#8c7b75,stroke:#4a4a4a,stroke-width:2px,color:white,font-weight:bold;
    classDef entity fill:#e8e8e8,stroke:#4a4a4a,stroke-width:1px,color:black;

    System((Sistema Integrador<br>UNITIK OSS/BSS)):::system
    Cliente["Cliente / Suscriptor"]:::entity
    Admin["Administrador"]:::entity
    Tecnico["Personal Técnico"]:::entity
    Cajero["Corresponsal (Cajero)"]:::entity
    MikroTik["Infraestructura de Red<br>(RouterBoard / MikroTik)"]:::entity
    Notificaciones["Servicio de<br>Notificaciones"]:::entity

    Cliente -- "Pagos, solicitudes de soporte" --> System
    Admin -- "Configuración de planes, moras y políticas" --> System
    Tecnico -- "Actas de instalación y registro" --> System
    Cajero -- "Registro de pagos en efectivo" --> System
    MikroTik -- "Estado de conexión" --> System

    System -- "Facturas electrónicas y portal" --> Cliente
    System -- "Comandos automáticos (suspender/reconectar)" --> MikroTik
    System -- "Mensajes automáticos (WhatsApp, SMS)" --> Notificaciones
    System -- "Alertas de mora y dashboard" --> Admin
    System -- "Órdenes de instalación" --> Tecnico