*Descripción* Como Administrador, quiero que el software se integre directamente con el servidor principal (RouterBoard), para que la suspensión y reconexión del servicio se ejecute automáticamente tras validar un pago, eliminando la notificación manual al técnico.

*Criterios de Aceptación*

1. Al presionar 'Validar Pago', el sistema debe conectarse mediante API/Script al RouterBoard y habilitar la MAC/IP del cliente.
2. Debe existir una bitácora técnica visible que registre el éxito o fallo del comando.
3. Si el comando falla, debe enviar una notificación push al panel del Técnico.

*Reglas de Negocio:* Esta es la funcionalidad crítica que alinea la operación técnica con la gestión administrativa (Gobernanza de TI).

### Wireframe
![Wireframe HU009](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/HU-09.png)