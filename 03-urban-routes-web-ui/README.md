# Urban Routes — Pruebas Web UI/UX, Pagos y Cross-Browser

## Contexto del Proyecto
Evaluación de calidad de la aplicación web **Urban Routes** enfocada en el flujo de alquiler de vehículos compartidos (tarifa *Casual*): consistencia visual contra diseño, formulario de método de pago/tarjeta bancaria, máquina de estados del botón *"Reservar"* y lógica de temporizador/cancelación.

## Mi Contribución Individual
* **Pruebas de Diseño UI (23 comprobaciones):** Audité elementos visuales en el mapa, panel *"Requisitos del pedido"* y modales de confirmación/cancelación comparando colores, textos y estados de botones contra la especificación.
* **Pruebas de Formularios de Pago (20 comprobaciones):** Validé reglas de negocio y Valores Límite en los campos *Número de tarjeta* (`11`, `12` y `13` dígitos, letras y símbolos) y *Código* (`1`, `2` y `3` dígitos, letras y vacío), además de flujos negativos con botones *"Cancelar"* y *"X"*.
* **Casos de Prueba de Lógica de Reserva (9 casos):** Validé los estados *Activo*, *Condicional* e *Inactivo* del botón *"Reservar"*, la transición del temporizador gratuito a cobro y la cancelación de viajes en **Google Chrome** y **Firefox** bajo resoluciones `800x600` y `1920x1080`.

## Decisiones Técnicas de QA
* **Cobertura Cross-Browser y Multi-Resolución:** Combiné ejecuciones en Chrome (`800x600`) y Firefox (`1920x1080`) para detectar tanto fallos de lógica como problemas de renderizado en pantallas compactas y de escritorio.
* **Priorización de pruebas negativas en pagos:** Además del flujo feliz de registro de múltiples tarjetas, enfoqué las pruebas en valores límite (`-1`, exacto, `+1`) y caracteres no permitidos, donde se concentró la mayor densidad de defectos (`QA-5` a `QA-13`).

## Resultados Medibles
| Módulo | Pruebas | Aprobadas | No Aprobadas | Omitidas | Bugs Reportados |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 1. Lista de comprobación — Diseño UI | 23 | 19 | 4 | 0 | 4 (`QA-1` a `QA-4`) |
| 2. Método de pago y Agregar tarjeta | 20 | 11 | 9 | 0 | 9 (`QA-5` a `QA-13`) |
| 3. Lógica del botón "Reservar" | 5 | 1 | 3 | 1 | 3 (`QA-14` a `QA-16`) |
| 4. Lógica de funciones de alquiler | 4 | 1 | 2 | 1 | 2 (`QA-18` a `QA-19`) |
| **Total** | **52** | **32** | **18** | **2** | **18 defectos en Jira** |

## Artefactos Incluidos
- [Checklists y casos de prueba cross-browser (Excel)](https://github.com/WbossT-Samano/qa-portfolio-daniel-samano/blob/main/03-urban-routes-web-ui/docs/03-urban-routes-web-uidocsurban-routes-web-tests.xlsx.xlsx)
- [Resumen de reportes de bugs destacados](./docs/bug-reports-destacados.md)
