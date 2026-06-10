# Correcciones aplicadas

Registra las correcciones realizadas en el proyecto.

| ID bug relacionado | Archivo modificado | Descripción de la corrección | Fragmento o explicación técnica | Prueba realizada | Resultado |
|---|---|---|---|---|---|
| BUG-001 | proyecto_a_revisar/js/app.js | Validación de teléfono corregida | Reemplazado `!datos.telefono.includes(10)` por `/^[0-9]{10}$/.test(datos.telefono)` | Enviar teléfono corto `123` | Muestra mensaje de error correcto |
| BUG-002 | proyecto_a_revisar/js/app.js | Condición de edad corregida | Cambiado `if (datos.edad < 12 && datos.edad > 80)` por `if (datos.edad < 12 || datos.edad > 80)` | Enviar edad `10` y `81` | Muestra mensaje de error correcto |
| BUG-003 | proyecto_a_revisar/js/app.js | Regla de clasificación ajustada | Cambiado `||` por `&&` en la línea de `En seguimiento` | Probar asistencia `90` y actividades `1` | Retorna `Requiere refuerzo` correctamente |
| BUG-004 | proyecto_a_revisar/js/app.js | Switch de cupo sugerido terminado | Agregados `break` en cada `case` | Seleccionar cada taller | Retorna 20, 15, 25 según taller |
| BUG-005 | proyecto_a_revisar/js/app.js | Conteo de certificados corregido | Reemplazado `registro.estado = 'Certificado'` por `registro.estado === 'Certificado'` | Registrar entrada certificada | Indicador de certificados actualizado |
| BUG-006 | proyecto_a_revisar/js/app.js | Bucle de resumen corregido | Cambiado `for (let i = 0; i <= registros.length; i++)` por `i < registros.length` | Ejecutar `generarResumen` | Retorna resumen sin undefined |
| BUG-007 | proyecto_a_revisar/js/app.js | IDs DOM alineados con HTML | Ajustados `document.getElementById('registro-form')`, `btn-reset`, `tabla-body` | Enviar formulario y resetear | UI responde y muestra filas correctamente |
| BUG-008 | proyecto_a_revisar/js/app.js | Validación de nombre ajustada | Cambiado `<= 3` por `< 3` | Ingresar nombre `Ana` | Nombre válido aceptado |

## Resumen técnico

Después de aplicar las correcciones en `proyecto_a_revisar/js/app.js`, el sistema valida correctamente los datos del formulario, clasifica los participantes de acuerdo con las reglas esperadas y actualiza los indicadores y la tabla de registros sin errores de DOM ni de flujo. Las funciones de soporte para pruebas `QAApp` también quedan estables, lo que permite ejecutar pruebas automáticas y futuras comparaciones.

## Riesgos que quedaron pendientes

Aunque el sistema ahora funciona con las reglas básicas del enunciado, aún es recomendable mejorar la interfaz y la experiencia de usuario con mensajes de error más claros, agregar eliminación de registros y ampliar la cobertura de pruebas automáticas para evitar regresiones futuras.
