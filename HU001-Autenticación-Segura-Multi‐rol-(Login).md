*Descripción* Como Usuario (Admin, Cliente, Técnico, Cajero), quiero iniciar sesión en el sistema con mis credenciales (cédula/correo y contraseña), para acceder de forma segura a mi entorno y funcionalidades correspondientes.

*Criterios de Aceptación*

1. El sistema debe validar las credenciales contra la base de datos comparando contraseñas encriptadas (ej. bcrypt).
2. Debe generar un token de sesión seguro (JWT) para mantener la sesión activa.
3. Debe aplicar Control de Acceso Basado en Roles (RBAC), redirigiendo al Administrador al Dashboard, al Cliente al Portal de Autogestión, etc.
4. Debe bloquear temporalmente la cuenta tras 5 intentos fallidos de inicio de sesión.

*Reglas de Negocio:* Para los clientes nuevos, las credenciales por defecto serán su número de identificación, pero el sistema debe obligar a cambiar la contraseña en el primer inicio de sesión.

### Wireframe
![Wireframe HU001 - Autenticación Segura](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/HU-01.png)