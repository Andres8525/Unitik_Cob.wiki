*Descripción* Como Administrador, quiero crear, editar y administrar los planes de internet (Fibra Óptica y Radio Enlace), para mantener actualizada la oferta comercial de la empresa y los precios de facturación en el sistema.

*Criterios de Aceptación*

1. El formulario debe requerir: Nombre del plan, velocidad, tipo de tecnología (Fibra/Radio) y valor mensual.
2. Debe permitir especificar el porcentaje de reúso de la red para dicho plan.
3. Los cambios de precio en un plan no deben alterar retroactivamente las facturas que ya fueron emitidas.

*Reglas de Negocio:* No se puede eliminar un plan de la base de datos si existen clientes activos asociados a este (solo se puede cambiar su estado a 'Inactivo').

### Wireframe
![Wireframe HU003](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/HU-03.png)