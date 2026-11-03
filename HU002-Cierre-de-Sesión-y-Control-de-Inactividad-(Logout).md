*Descripción* Como Usuario, quiero cerrar mi sesión de forma segura, para proteger la información de la empresa y mis datos personales, especialmente en dispositivos compartidos.

*Criterios de Aceptación*

1. Al presionar 'Cerrar Sesión', el sistema debe invalidar/destruir el token JWT en el lado del cliente (borrar LocalStorage/Cookies).
2. Debe redirigir inmediatamente a la pantalla principal de Login.
3. El sistema debe implementar un 'timeout' (cierre automático) tras 30 minutos de inactividad para los roles administrativos y técnicos.

*Reglas de Negocio:* Una vez cerrada la sesión, el usuario no debe poder retroceder (back en el navegador) a una vista protegida sin volver a autenticarse.

### Wireframe
![Wireframe HU002](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/HU-02.png)