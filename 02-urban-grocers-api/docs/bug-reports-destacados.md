# Resumen de Defectos Críticos de API — Urban Grocers

Durante las pruebas funcionales y de validación de contrato sobre la API REST de **Urban Grocers** (**24 casos ejecutados** en Postman), se detectaron **15 defectos de backend** en los servicios de gestión de kits y cálculo de envíos.

A continuación se documentan los **3 hallazgos críticos de mayor impacto** (el detalle completo de peticiones, payloads y respuestas JSON se encuentra en la [matriz de pruebas en Excel](./02-urban-grocers-apidocsurban-grocers-api-tests.xlsx.xlsx)).

---

## 1. Error `500 Internal Server Error` exponiendo sintaxis SQL ante datos inválidos

* **Endpoints afectados:** `POST /api/v1/kits/:id/products` y `POST /order-and-go/v1/delivery`
* **Severidad:** Crítica (Validación y Seguridad)
* **Prioridad:** Alta

**Pasos para reproducir:**
1. Enviar una petición `POST` a `/api/v1/kits/6/products` enviando tipos de datos no enteros en `quantity` (por ejemplo `"dos"` o `1.5`), enviando un ID decimal en la URL (`/kits/1.5/products`), u omitiendo el campo obligatorio `quantity` en el cuerpo JSON.
2. Analizar el código de estado y el cuerpo de la respuesta HTTP.

**Resultado actual:** El servidor devuelve `500 Internal Server Error` exponiendo en la respuesta mensajes internos de la base de datos PostgreSQL (`invalid input syntax for type integer`).  
**Resultado esperado:** La API debe validar los tipos de datos y campos obligatorios antes de consultar la base de datos, respondiendo con un error controlado `400 Bad Request` (o `404 Not Found` para parámetros de ruta inválidos).

---

## 2. El servicio de Kits permite superar el límite máximo de 30 productos y acepta IDs inexistentes

* **Endpoint afectado:** `POST /api/v1/kits/:id/products`
* **Severidad:** Alta (Violación de reglas de negocio)
* **Prioridad:** Alta

**Pasos para reproducir:**
1. Partiendo de un kit con estado limpio (`0` productos en `:id=6`), agregar unidades mediante pruebas de valores límite (`29`, `30` y `31` productos acumulados).
2. Ejecutar también peticiones enviando un `id` de producto inexistente (`99999`) o cantidades inválidas (`0`, `-1`, `null`).

**Resultado actual:** El endpoint permite acumular más de 30 productos en un mismo kit y procesa solicitudes con IDs de producto inexistentes o cantidades negativas/nulas sin rechazar la operación.  
**Resultado esperado:** El backend debe bloquear la adición cuando el total supere el límite permitido de 30 unidades y retornar `400 Bad Request` o `404 Not Found` ante IDs inexistentes o cantidades menores a 1.

---

## 3. Cálculo erróneo de tarifas de envío y aceptación de pedidos fuera de horario

* **Endpoint afectado:** `POST /order-and-go/v1/delivery`
* **Severidad:** Alta (Lógica financiera y operativa)
* **Prioridad:** Alta

**Pasos para reproducir:**
1. Enviar peticiones `POST` con pesos en valores límite (`3.1 kg` y `6.1 kg`) para validar `hostDeliveryCost` y `clientDeliveryCost`.
2. Enviar una solicitud de entrega programada fuera del horario operativo (`hora 7`) y otra con valores `null`, `"@"` o campos obligatorios faltantes.

**Resultado actual:** El servicio calcula de forma incorrecta las tarifas de envío a partir de `3.1 kg` y `6.1 kg`, acepta solicitudes en horario no permitido (`hora 7`) y responde `200 OK` ante esquemas JSON incompletos o con caracteres inválidos.  
**Resultado esperado:** Aplicar los tabuladores de tarifa correspondientes a cada rango de peso y rechazar con `400 Bad Request` cualquier petición fuera de horario o con estructura inválida.

---

## Navegación
* [Matriz completa de casos de prueba (Excel)](./02-urban-grocers-apidocsurban-grocers-api-tests.xlsx.xlsx)
* [Volver a la descripción general de Urban Grocers](../README.md)
