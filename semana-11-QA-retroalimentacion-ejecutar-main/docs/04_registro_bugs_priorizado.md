# Registro de bugs priorizado

Completa esta tabla con los errores encontrados durante la revisión del proyecto.

## Escala sugerida

**Severidad:** Crítica, Alta, Media, Baja.  
**Prioridad:** P1, P2, P3, P4.  
**Estado:** Abierto, En corrección, Corregido, Pendiente, No reproducible.

| ID | Título del bug | Tipo de error | Archivo / línea aproximada | Pasos para reproducir | Resultado esperado | Resultado obtenido | Evidencia | Severidad | Prioridad | Estado |
|---|---|---|---|---|---|---|---|---|---|---|
| BUG-001 | Validación de teléfono incorrecta | Lógica / validación | proyecto_a_revisar/js/app.js, validarDatos | Ingresar teléfono corto `123` | Mostrar error de teléfono inválido | No muestra error porque `includes(10)` no valida longitud | Prueba en formulario y código | Alta | P1 | Corregido |
| BUG-002 | Condición de edad imposible | Lógica / validación | proyecto_a_revisar/js/app.js, validarDatos | Ingresar edad `10` o `81` | Mostrar error de edad fuera de rango | No muestra error porque la condición usa `&&` en lugar de `||` | Prueba en formulario y código | Alta | P1 | Corregido |
| BUG-003 | Clasificación incorrecta de participante | Lógica / flujo | proyecto_a_revisar/js/app.js, clasificarParticipante | Asistencia `90`, actividades `1` | Estado `Requiere refuerzo` | Estado `En seguimiento` | Prueba de clasificación y código | Media | P2 | Corregido |
| BUG-004 | Cálculo de cupo sugerido fallido | Lógica / flujo | proyecto_a_revisar/js/app.js, calcularCupoSugerido | Seleccionar taller `huerta`, `programacion`, `emprendimiento` | Cupo recomendado según taller | Siempre retorna `10` por falta de `break` | Prueba en formulario y código | Media | P2 | Corregido |
| BUG-005 | Conteo de certificados erróneo | Lógica / filtro | proyecto_a_revisar/js/app.js, actualizarIndicadores | Registrar participante con estado `Certificado` | Contador de certificados incrementa | No incrementa o calcula mal por asignación `=` | Prueba de indicador y código | Alta | P2 | Corregido |
| BUG-006 | Generar resumen con índice fuera de rango | Lógica / error de runtime | proyecto_a_revisar/js/app.js, generarResumen | Llamar `generarResumen([{ nombre: 'Ana' }])` | Retorna resumen con nombres | Aparece `undefined` o error | Prueba de función y código | Baja | P3 | Corregido |
| BUG-007 | IDs DOM mal alineados impiden la UI | Integración DOM | proyecto_a_revisar/js/app.js / proyecto_a_revisar/index.html | Enviar formulario o resetear | Formulario se procesa y filas se agregan | No funciona porque se usa `registro-form`, `btn-reset`, `tabla-body` | Prueba de interfaz y código | Alta | P1 | Corregido |
| BUG-008 | Validación de nombre excluye 3 caracteres válidos | Lógica / validación | proyecto_a_revisar/js/app.js, validarDatos | Ingresar nombre `Ana` | Permitir nombre de 3 caracteres | Considera inválido con `<= 3` | Prueba en formulario y código | Baja | P3 | Corregido |

## Priorización final

Indica los tres bugs que corregirás primero y justifica la decisión.

| Orden | ID del bug | Justificación técnica | Riesgo si no se corrige |
|---|---|---|---|
| 1 | BUG-001 | Bloquea la validación de datos de contacto y permite registros inválidos | Usuarios pueden registrar teléfonos inválidos y el flujo acepta datos corruptos |
| 2 | BUG-002 | La condición de edad es totalmente inválida y acepta datos fuera de rango | Permite registros con edad fuera de rango, rompiendo la lógica de validación |
| 3 | BUG-007 | Fallas de integración DOM impiden el funcionamiento básico de la UI | El formulario y la tabla no responden correctamente al usuario |
