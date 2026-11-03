*Descripción* Como Administrador, quiero configurar las fechas de corte y el porcentaje de interés por mora, para automatizar las reglas de suspensión y los cobros adicionales según las directrices de Gobernanza de TI de UNITIK.

*Criterios de Aceptación*

1. Debe permitir establecer rangos de fechas de corte masivas (ej. entre el día 1 y 10 del mes).
2. Debe permitir registrar excepciones de clientes ('promesas de pago' de 7 a 15 días), pausando el script de corte automático.
3. Debe calcular y sumar automáticamente el cargo de 'dos mensualidades' si el usuario excede el tiempo límite de mora establecido.

*Reglas de Negocio:* Toda modificación en los porcentajes de mora debe registrarse en la bitácora de auditoría (quién y cuándo hizo el cambio).

### Wireframe
![Wireframe HU004](https://github.com/Andres8525/Unitik_Cob/blob/main/assets/HU-04.png)