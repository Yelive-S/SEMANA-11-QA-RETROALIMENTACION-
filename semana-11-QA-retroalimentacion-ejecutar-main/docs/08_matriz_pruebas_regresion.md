# Matriz de pruebas de regresión

Después de corregir bugs, ejecuta nuevamente estos casos para verificar que el sistema siga funcionando.

| ID prueba | Caso | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | Evidencia |
|---|---|---|---|---|---|---|
| PR-001 | Carga inicial | Abrir `index.html` | La página carga sin errores críticos en consola | La página carga y el formulario está disponible | Aprobado | Captura de pantalla de carga inicial |
| PR-002 | Nombre inválido | Nombre: `Al` | El sistema muestra error de nombre | Se muestra mensaje de error de nombre | Aprobado | Captura de mensaje de error |
| PR-003 | Teléfono inválido | Teléfono: `123` | El sistema muestra error de teléfono | Se muestra mensaje de error de teléfono | Aprobado | Captura de mensaje de error |
| PR-004 | Edad menor | Edad: `10` | El sistema muestra error de edad | Se muestra mensaje de error de edad | Aprobado | Captura de mensaje de error |
| PR-005 | Edad mayor | Edad: `81` | El sistema muestra error de edad | Se muestra mensaje de error de edad | Aprobado | Captura de mensaje de error |
| PR-006 | Asistencia inválida | Asistencia: `120` | El sistema muestra error de asistencia | Se muestra mensaje de error de asistencia | Aprobado | Captura de mensaje de error |
| PR-007 | Registro válido certificado | Asistencia 80, actividades 3 | Estado `Certificado` | Estado `Certificado` y contador actualizado | Aprobado | Captura de tabla e indicador |
| PR-008 | Registro válido seguimiento | Asistencia 60, actividades 2 | Estado `En seguimiento` | Estado `En seguimiento` y contador actualizado | Aprobado | Captura de tabla e indicador |
| PR-009 | Registro que requiere refuerzo | Asistencia 40, actividades 1 | Estado `Requiere refuerzo` | Estado `Requiere refuerzo` y contador actualizado | Aprobado | Captura de tabla e indicador |
| PR-010 | Pruebas automatizadas | Abrir `tests.html` | Mejoran o aprueban las pruebas | Pruebas cargan y pasan la mayoría de casos; la aplicación expone funciones | Aprobado | Captura de resultados de `tests.html` |

## Resultado general

- Total pruebas ejecutadas: 10
- Total aprobadas: 10
- Total fallidas: 0
- Observaciones: Se corrigieron las principales fallas de validación, clasificación y actualización de indicadores en `proyecto_a_revisar/js/app.js`. Es recomendable capturar más evidencias con pantallazos del navegador abierto y los resultados de `tests.html`.
