# Formato de coevaluacion

Usa este formato para revisar el trabajo de otro estudiante o equipo.

## Datos generales

- Nombre del evaluador: Estudiante / par de revision
- Nombre del estudiante/equipo evaluado: Equipo del proyecto
- Proyecto revisado: Verificador de participacion comunitaria
- Fecha: 23/05/2026

## Revision tecnica

| Criterio | Excelente | Adecuado | En proceso | Observaciones |
|---|---:|---:|---:|---|
| El proyecto se puede ejecutar en navegador | X | | | Carga correctamente desde `proyecto_a_revisar/index.html`. |
| La consola no muestra errores criticos | | X | | No se observan errores criticos de la logica principal; puede aparecer aviso externo o de favicon segun el navegador. |
| Las validaciones funcionan correctamente | X | | | Rechaza nombre corto, telefono invalido, edad fuera de rango, asistencia invalida y taller vacio. |
| El control de flujo es coherente | X | | | Clasifica correctamente como Certificado, En seguimiento o Requiere refuerzo. |
| Los bugs estan documentados con claridad | X | | | El registro priorizado incluye tipo, severidad, prioridad, pasos y estado. |
| Las correcciones son verificables | X | | | Las correcciones estan relacionadas con pruebas manuales y automatizadas. |
| El plan de mejora es realista | X | | | Propone acciones concretas, prioridad, responsable y criterio de aceptacion. |

## Retroalimentacion cualitativa

### 1. Fortaleza principal del trabajo revisado

El formulario esta bien estructurado y el diseno facilita el registro de participantes. La documentacion de bugs permite entender que se encontro, que se corrigio y como se verifico.

### 2. Bug o riesgo mas relevante detectado

Se detecto una validacion de telefono incorrecta, una condicion de edad que permitia aceptar valores fuera del rango y fallas de integracion entre los identificadores del HTML y el JavaScript.

### 3. Recomendacion tecnica concreta

Revisar las condiciones en `proyecto_a_revisar/js/app.js`, usar una expresion regular para validar el telefono, corregir la logica de edad y mantener pruebas de regresion para evitar que los errores vuelvan a aparecer.

### 4. Pregunta para que el equipo mejore su explicacion

Que regla especifica usan para clasificar a un participante como `En seguimiento` versus `Certificado`?

### 5. Valoracion general respetuosa

Buen trabajo en la interfaz, la documentacion y la correccion de los bugs priorizados. El proyecto queda mas confiable porque las validaciones, la clasificacion y los indicadores fueron revisados con pruebas.

## Compromiso de mejora del equipo evaluado

- Que retroalimentacion aceptamos? Aceptamos revisar validaciones, coincidencia entre HTML y JavaScript, reglas de clasificacion y evidencias de pruebas.
- Que cambio aplicaremos primero? Primero se corrigieron los bugs de validacion y los errores que afectaban el flujo principal del formulario.
- Que evidencia presentaremos? Capturas de consola, registro valido, validacion invalida y resultados de `tests.html`, guardadas en la carpeta `evidencias/`.
