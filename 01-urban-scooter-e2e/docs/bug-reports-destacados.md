# Resumen de Reportes de Bugs Destacados — Urban Scooter

Durante la ejecución de la suite integral de pruebas de **Urban Scooter** (**127 casos ejecutados**), se identificaron y documentaron **23 defectos únicos** distribuidos entre Web UI, aplicación móvil Android, API REST y base de datos.

A continuación se detallan los **3 defectos críticos y de mayor impacto técnico** detectados durante el ciclo de pruebas (el registro completo de incidencias se encuentra en la [suite de pruebas en Excel](./urban-scooter-test-suite.xlsx)).

---

## 1. `PROYEC-1` — Botón de confirmación "Sí" no responde al crear un pedido en Google Chrome

* **Módulo / Entorno:** Web UI & Funcional · Google Chrome (resoluciones `1280x720` y `1920x1080`)
* **Severidad:** Crítica (Bloqueante en Chrome)
* **Prioridad:** Alta

**Pasos para reproducir:**
1. Abrir la aplicación web de Urban Scooter en Google Chrome.
2. Completar el formulario *"¿Para quién es el scooter?"* con datos válidos.
3. Completar el formulario *"Acerca del alquiler"* con fecha y duración válidas y hacer clic en **Pedir**.
4. En el modal de confirmación *"¿Quieres hacer el pedido?"*, hacer clic en el botón **Sí**.

**Resultado actual:** El botón **Sí** no ejecuta ninguna acción; el modal permanece abierto y no se genera el número de rastreo del pedido.  
**Resultado esperado:** El sistema debe confirmar la solicitud, cerrar el modal y mostrar la ventana emergente con el número de orden generado (comportamiento verificado correctamente en Opera 71+).

---

## 2. `PROYEC-18` — Notificación push de vencimiento no se dispara a las 9:59 p.m. en app de repartidores

* **Módulo / Entorno:** Mobile Android · Emulador Android Studio (Pixel 5, Build `2023-05-22`)
* **Severidad:** Alta (Bloqueó 3 casos de prueba dependientes)
* **Prioridad:** Alta

**Pasos para reproducir:**
1. Iniciar sesión en la aplicación móvil de repartidores en Android con un pedido activo asignado.
2. Configurar la hora del dispositivo a las 9:59 p.m. (ventana previa de 2 horas antes del límite de entrega).
3. Verificar la bandeja de notificaciones del sistema con conexión activa.

**Resultado actual:** La aplicación no emite la alerta push de próximo vencimiento, dejando sin cobertura los escenarios posteriores de interacción con la notificación (marcados como `BLOQUEADO` bajo trazabilidad de este ticket).  
**Resultado esperado:** El sistema debe disparar la notificación push exactamente a las 9:59 p.m. alertando al repartidor sobre el tiempo restante de entrega.

---

## 3. `PROYEC-26` — Registros huérfanos en tabla `Orders` al eliminar un repartidor vía API (`DELETE /api/v1/courier/:id`)

* **Módulo / Entorno:** Backend API REST & Base de Datos (PostgreSQL) · Postman
* **Severidad:** Alta (Integridad de datos)
* **Prioridad:** Media-Alta

**Pasos para reproducir:**
1. Crear un repartidor mediante `POST /api/v1/courier` y asociarle al menos un pedido activo en la tabla `Orders`.
2. Ejecutar una petición `DELETE /api/v1/courier/:id` enviando el `id` válido del repartidor creado.
3. Consultar directamente las tablas `Couriers` y `Orders` en la base de datos.

**Resultado actual:** El endpoint responde con código `200 OK` (`{"ok": true}`) y elimina el registro en `Couriers`, pero los pedidos vinculados en la tabla `Orders` permanecen almacenados sin relación válida (registros huérfanos).  
**Resultado esperado:** Al eliminar un repartidor, la lógica de negocio y la base de datos deben gestionar en cascada los pedidos asociados o restringir la eliminación mientras existan órdenes activas.

---

## Navegación
* [Suite completa de pruebas y log de 23 defectos (Excel)](./urban-scooter-test-suite.xlsx)
* [Volver a la descripción general de Urban Scooter](../README.md)
