*Descripción* Como Corresponsal (Cajero), quiero buscar clientes y registrar pagos en efectivo recibidos en el punto físico, para formalizar el recaudo y disparar inmediatamente la reconexión de los clientes suspendidos.

*Criterios de Aceptación*

1. El buscador debe ser ágil, permitiendo ubicar al usuario por nombre, cédula o código de contrato.
2. Al confirmar el pago en efectivo, el estado de la factura debe cambiar a 'Pagada' sin requerir validación de nivel superior.
3. Esta acción debe gatillar inmediatamente el script de reconexión descrito en la HU-09.

*Reglas de Negocio:* El Cajero solo puede registrar ingresos en efectivo. No tiene permisos para anular facturas, modificar planes o aplicar descuentos.

### Wireframe
![Wireframe HU011](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/HU-11.png)