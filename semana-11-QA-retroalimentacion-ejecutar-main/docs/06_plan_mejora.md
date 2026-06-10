# Plan de mejora

El plan de mejora permite transformar los hallazgos de QA en acciones concretas para fortalecer el proyecto.

## Objetivo del plan

Describe qué se busca mejorar en la siguiente versión del proyecto.

**Objetivo:**

Mejorar la calidad del sistema de registro asegurando validaciones precisas, resultados de clasificación correctos, una interfaz confiable y una mayor cobertura de pruebas de regresión.

## Acciones de mejora

| ID | Mejora propuesta | Relación con bug o necesidad | Prioridad | Responsable | Criterio de aceptación | Evidencia esperada |
|---|---|---|---|---|---|---|
| PM-001 | Añadir validaciones adicionales de formato para nombre y teléfono | Relacionado con BUG-001 y BUG-008 | Alta | Equipo | El sistema rechaza nombres menores a 3 caracteres y teléfonos con formato incorrecto | Registro de prueba con errores capturado |
| PM-002 | Mejorar mensajes de error de la interfaz | Necesidad de usabilidad | Media | Equipo | Mensajes de error aparecen con texto claro y accesible | Captura de pantalla de mensajes en la UI |
| PM-003 | Crear función para eliminar registros y actualizar indicadores | Mejora funcional | Media | Equipo | Permite borrar un registro sin recargar la página | Evidencia de eliminación de registro |
| PM-004 | Extender pruebas automáticas en `tests.js` | Necesidad de fiabilidad | Alta | Equipo | Se agregan pruebas para casos límite y funciones existentes | `tests.html` muestra todos los casos aprobados |
| PM-005 | Documentar resultados y evidencias en `evidencias/` | Necesidad de entrega completa | Baja | Equipo | Incluye capturas de consola, pruebas y formulario funcionando | Carpeta `evidencias` con al menos 3 archivos |

## Mejoras sugeridas por pares

| Compañero/equipo que sugirió | Recomendación recibida | ¿Se aplicó? | Justificación |
|---|---|---|---|
| Par de revisión | Verificar coincidencia entre IDs del HTML y el JS | Sí | Evita fallas en eventos y muestra de datos |
| Par de revisión | Validar correctamente el campo teléfono con regex | Sí | Protege contra números inválidos |
| Par de revisión | Ajustar la lógica de clasificación de certificados | Sí | Mejora la coherencia de los estados |

## Reflexión final

Responde:

1. ¿Cuál fue el error más importante encontrado?
2. ¿Qué aprendiste sobre depuración sistemática?
3. ¿Cómo ayudó la retroalimentación de pares a mejorar el proyecto?
4. ¿Qué harías diferente en una próxima entrega?

**Respuesta:**

1. El error más importante fue la validación del teléfono y la condición de edad, porque permitían datos inválidos que quebraban la lógica del sistema.
2. Aprendí que depurar sistemáticamente implica separar validación, cálculo y renderizado, y comprobar cada función con casos límite.
3. La retroalimentación de pares ayudó a identificar rápidamente inconsistencias de DOM y reglas lógicas que no se ven solo con la lectura inicial.
4. En la próxima entrega revisaría primero la correspondencia entre HTML y JS y dejaría pruebas automatizadas listas antes de cambiar la lógica.
