# Urban Grocers — Pruebas Manuales de API REST (Kits y Delivery)

## Contexto del Proyecto
Validación a nivel de backend de la API REST de **Urban Grocers** utilizando **Postman** y documentación **Apidoc**, verificando contratos JSON, reglas de negocio de cálculo de tarifas de envío, límites de acumulación en kits y manejo de errores HTTP.

## Mi Contribución Individual
* Diseñé y ejecuté **24 casos de prueba** (positivos, negativos, Partición de Equivalencia y Valores Límite) sobre dos endpoints críticos:
  * `POST /api/v1/kits/:id/products` (14 casos): límites acumulados (29, 30 y 31 productos), IDs inexistentes/inválidos en path (`0`, `-1`, `1.5`), cantidades negativas, cero, decimales, `null`, strings y omisión de campos obligatorios.
  * `POST /order-and-go/v1/delivery` (10 casos): cálculo de `hostDeliveryCost` y `clientDeliveryCost` por rangos de peso (`0`, `3.0`, `3.1`, `6.1 kg`), cantidad (`8` y `9 pzas`), horarios fuera de servicio (`hora 7`) y validación de esquema JSON.
* Documenté payloads exactos, respuestas obtenidas y reportes reproducibles de defectos en Jira.

## Decisiones Técnicas de QA
* **Control de precondiciones con estado limpio:** Para los casos de valores límite en kits (`29`, `30` y `31` unidades), establecí la precondición explícita de iniciar con el kit `:id=6` en `0` productos para evitar contaminación entre ejecuciones consecutivas.
* **Detección de errores `500` no controlados en servidor:** Al inyectar tipos de datos inválidos (`"dos"`, `1.5`, parámetro `id=1.5` en URL o ausencia de `quantity`), el servidor arrojó `500 Internal Server Error` exponiendo errores internos de sintaxis SQL/PostgreSQL (`invalid input syntax for type integer`) en lugar de devolver `400 Bad Request` o `404 Not Found`. Todos fueron clasificados como fallos críticos de validación y seguridad.

## Resultados Medibles
| Endpoint | Casos Ejecutados | Passed | Failed | Hallazgos Clave |
| :--- | :---: | :---: | :---: | :--- |
| `POST /api/v1/kits/:id/products` | 14 | 5 | 9 | Acepta IDs inexistentes (`99999`), cantidades `0`/`-1`/`null`, excede límite de 30 productos y devuelve `500` en 4 pruebas de validación |
| `POST /order-and-go/v1/delivery` | 10 | 4 | 6 | Errores en cálculo de tarifas para `3.1 kg` y `6.1 kg`, permite entregas fuera de horario (`hora 7`) y responde `200 OK` ante `null`, campos faltantes y `"@"` |
| **Total** | **24** | **9** | **15** | **15 defectos de backend detectados** |

## Artefactos Incluidos
- [Matriz de casos de prueba y respuestas JSON (Excel)](https://github.com/WbossT-Samano/qa-portfolio-daniel-samano/blob/main/02-urban-grocers-api/docs/02-urban-grocers-apidocsurban-grocers-api-tests.xlsx.xlsx)
- [Resumen de defectos críticos de API](./docs/bug-reports-destacados.md)
