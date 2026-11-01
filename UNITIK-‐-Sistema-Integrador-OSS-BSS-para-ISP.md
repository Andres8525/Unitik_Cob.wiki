📖 Documentación Técnica y Backlog - Proyecto UNITIK
Bienvenido a la Wiki oficial del proyecto UNITIK - Sistema Integrador OSS/BSS para ISP Regional. Esta sección documenta la arquitectura del sistema (mediante el modelo C4 y UML) y el backlog de Historias de Usuario que guían el desarrollo de los módulos de software.

🏗️ 1. Arquitectura del Sistema
1.1 Diagrama de Contexto (Nivel 0)
Este diagrama ilustra cómo el sistema central de UNITIK interactúa con los usuarios (clientes, administradores, técnicos, cajeros) y los sistemas externos (MikroTik, pasarelas de notificaciones).

<img width="153" height="150" alt="Modulo de Clientes Control-2026-10-31-163328" src="https://github.com/user-attachments/assets/11bc7378-114c-4de7-86f0-5fa5ea46df51" />

1.2 Diagrama de Clases - Modelo de Dominio (Base de Datos)
Representa las entidades persistentes en PostgreSQL mapeadas a través de Prisma ORM, con sus respectivos enumeradores, atributos encapsulados y multiplicidades.


1.3 Diagrama de Clases - Arquitectura Lógica (API NestJS)
Muestra las dependencias inyectadas entre Controladores (exposición de la API REST) y Servicios (Lógica de negocio).

1.4 Diagrama de Despliegue (Infraestructura y Contenedores)
Esquema de distribución del software sobre los contenedores Docker y su integración con los equipos físicos en Cumbitara.

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="21" class="" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">📋 2. Backlog del Proyecto - Historias de Usuario</h2><p data-path-to-node="22" style="--animation-duration: 469ms; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><span class="" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">A continuación se detallan los requerimientos funcionales estructurados por módulos bajo la metodología ágil.</span></p><h3 data-path-to-node="23" class="" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">🔐 Módulo de Seguridad y Autenticación</h3>
Atributo | HU-01: Autenticación Segura Multi-rol (Login)
-- | --
Actor (Rol) | Usuario (Admin, Cliente, Técnico, Cajero)
Descripción | Como Usuario, quiero iniciar sesión en el sistema con mis credenciales (cédula/correo y contraseña), para acceder de forma segura a mi entorno y funcionalidades correspondientes.
Criterios de Aceptación | 1. El sistema debe validar las credenciales comparando contraseñas encriptadas (bcrypt).2. Debe generar un token JWT seguro.3. Debe aplicar Control de Acceso Basado en Roles (RBAC), redirigiendo según perfil.4. Bloqueo temporal tras 5 intentos fallidos.
Reglas de Negocio | Credenciales por defecto para clientes nuevos: su cédula. El sistema debe obligar a cambiar la contraseña en el primer inicio de sesión.
Prioridad | 🔴 Crítica
Wireframe | (Insertar enlace/imagen de mockups aquí)

</body></html><!--EndFragment-->
</body>
</html>
