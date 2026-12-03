# Urban Scooter — Suite Integral de Pruebas QA (Web, Android, API REST y BD)

## Contexto del Proyecto
Validación integral de la plataforma **Urban Scooter** (servicio de alquiler de scooters eléctricos) abarcando la aplicación web para clientes, la aplicación móvil de repartidores en Android, los endpoints de la API REST y la integridad de datos en base de datos.

## Mi Contribución Individual
* **Análisis de requisitos y modelado:** Descompuse los requerimientos del producto en un [mapa mental en Miro](https://miro.com/app/board/uXjVEWm9TJY=/?share_link_id=60391112737) antes de iniciar el diseño de pruebas.
* **Pruebas Web y Validación de Datos:** Diseñé y ejecuté una checklist de **36 verificaciones** funcionales/UI (comparando contra Figma en `1280x720` y `1920x1080`) y una matriz de **61 pruebas de datos** aplicando Partición de Equivalencia y Valores Límite sobre formularios de pedido y alquiler.
* **Pruebas Móviles (Android):** Redacté y ejecuté **8 casos de prueba** en emulador Android Studio (Pixel 5, Build `2023-05-22`) para validar notificaciones push de vencimiento (ventana de 2 horas) y manejo de pérdida/recuperación de conexión a Internet.
* **Pruebas de API REST e Integridad en BD:** Ejecuté **22 comprobaciones** sobre 4 endpoints (`POST /api/v1/courier`, `DELETE /api/v1/courier/:id`, `GET /api/v1/orders/track`, `PUT /api/v1/orders/cancel`) verificando códigos HTTP, cifrado de contraseñas (`passwordHash`) y borrado en cascada entre las tablas `Couriers` y `Orders`.

## Decisiones Técnicas de QA
* **Desbloqueo de entorno ante defecto crítico (`PROYEC-1`):** Al detectar que el botón de confirmación `"Sí"` no respondía en Google Chrome (impidiendo crear pedidos), documenté el defecto bloqueante y continué la ejecución del Bloque 2 (*Estado del pedido*) en **Opera 71+** para no detener la cobertura del flujo completo.
* **Trazabilidad de bloqueos en Mobile (`PROYEC-18`):** Al fallar el disparo de la notificación push a las 9:59 p.m., marqué los 3 casos dependientes como `BLOQUEADO` vinculados al ticket raíz en lugar de reportar falsos fallos independientes.
* **Validación más allá del HTTP `200 OK`:** En `DELETE /api/v1/courier/:id`, aunque la API respondió `200 OK`, audité directamente la base de datos y detecté el defecto `PROYEC-26` (los pedidos vinculados en `Orders` quedaban huérfanos).

## Resultados Medibles
| Módulo | Pruebas Ejecutadas | Aprobadas | No Aprobadas | Bloqueadas | Defectos Únicos |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Web — Checklist Funcional y UI | 36 | 26 | 10 | 0 | 13* |
| Web — Validación de Datos (PE / VL) | 61 | 47 | 14 | 0 | 13* |
| Mobile Android — Push y Modo Offline | 8 | 3 | 2 | 3 | 2 |
| Backend — API REST y Base de Datos | 22 | 16 | 6 | 0 | 6 |
| **Total** | **127** | **92** | **32** | **3** | **23 defectos únicos** |

*\*Algunos defectos web se reflejan simultáneamente en la checklist funcional y en la matriz de validación de datos.*

## Artefactos Incluidos
* [Suite completa de pruebas (Excel)]([01-urban-scooter-e2e/docs/urban-scooter-e2edocsurban-scooter-test-suite.xlsx](https://github.com/WbossT-Samano/qa-portfolio-daniel-samano/blob/main/01-urban-scooter-e2e/docs/urban-scooter-e2edocsurban-scooter-test-suite.xlsx))
* [Mapa mental de descomposición funcional (Miro)](https://miro.com/app/board/uXjVEWm9TJY=/?share_link_id=60391112737)
* [Resumen de reportes de bugs destacados](./docs/bug-reports-destacados.md)
