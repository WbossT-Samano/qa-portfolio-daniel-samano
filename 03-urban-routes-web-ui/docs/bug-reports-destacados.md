# Resumen de Reportes de Bugs Destacados — Urban Routes

Durante la evaluación de calidad de **Urban Routes** (**52 pruebas ejecutadas** en Google Chrome `800x600` y Firefox `1920x1080`), se documentaron **18 defectos en Jira** (`QA-1` a `QA-19`) distribuidos entre diseño UI, validación de métodos de pago, estados del botón de reserva y lógica de alquiler.

A continuación se resumen los **3 hallazgos funcionales y de negocio más relevantes** (el registro completo de casos y defectos se encuentra en la [matriz de pruebas en Excel](./03-urban-routes-web-uidocsurban-routes-web-tests.xlsx.xlsx)).

---

## 1. `QA-5` a `QA-13` — Validación deficiente de valores límite y caracteres en el formulario *Agregar tarjeta*

* **Módulo / Entorno:** Método de pago · Chrome (`800x600`) y Firefox (`1920x1080`)
* **Severidad:** Alta (Integridad de datos de pago)
* **Prioridad:** Alta

**Pasos para reproducir:**
1. Seleccionar una ruta válida, elegir la tarifa *Casual* y abrir el modal **Método de pago → Agregar tarjeta**.
2. Ejecutar pruebas de Valores Límite y particiones inválidas en **Número de tarjeta** (`11`, `12` y `13` dígitos, letras y símbolos especiales) y en **Código** (`1`, `2` y `3` dígitos, letras y campo vacío).
3. Probar la cancelación del flujo mediante los botones **Cancelar** y **X** tras ingresar datos parciales.

**Resultado actual:** El formulario permite avanzar o habilita acciones con longitudes fuera de especificación y caracteres no numéricos en campos bancarios, acumulando 9 incidencias (`QA-5` a `QA-13`) en la validación del modal de pago.  
**Resultado esperado:** El sistema debe restringir estrictamente la entrada a dígitos numéricos en la longitud especificada, mantener deshabilitado el botón de confirmación ante valores límite inválidos (`-1` o `+1`) y limpiar correctamente el estado al cerrar con **Cancelar** o **X**.

---

## 2. `QA-14` a `QA-16` — Transiciones incorrectas en la máquina de estados del botón *"Reservar"*

* **Módulo / Entorno:** Lógica del botón *"Reservar"* · Cross-Browser (Chrome / Firefox)
* **Severidad:** Alta (Flujo principal de conversión)
* **Prioridad:** Alta

**Pasos para reproducir:**
1. Configurar puntos de origen y destino en el mapa y seleccionar la tarifa *Casual*.
2. Evaluar los estados **Inactivo**, **Condicional** y **Activo** del botón **Reservar** al alternar la selección de vehículo disponible y método de pago registrado.

**Resultado actual:** El botón **Reservar** no actualiza su estado de habilitación de forma consistente ante cambios en las precondiciones de reserva (`QA-14` a `QA-16`), permitiendo intentos de reserva incompletos o bloqueando la continuidad cuando los requisitos ya fueron cumplidos.  
**Resultado esperado:** El botón debe permanecer **Inactivo** hasta cumplir las precondiciones mínimas y transicionar únicamente a **Activo** cuando exista ruta, vehículo seleccionado y método de pago válido.

---

## 3. `QA-18` a `QA-19` — Fallos en la transición del temporizador gratuito a cobro y cancelación de alquiler

* **Módulo / Entorno:** Lógica de funciones de alquiler · Cross-Browser (Chrome / Firefox)
* **Severidad:** Alta (Lógica de facturación y ciclo de vida del viaje)
* **Prioridad:** Media-Alta

**Pasos para reproducir:**
1. Confirmar una reserva en tarifa *Casual* e iniciar el contador de tiempo gratuito de espera.
2. Observar la transición al finalizar el tiempo de cortesía y ejecutar la acción de cancelación del alquiler activo.

**Resultado actual:** Se detectaron inconsistencias en la actualización del estado del temporizador al pasar a tarifa con costo y en el flujo de cancelación del viaje (`QA-18` a `QA-19`).  
**Resultado esperado:** Al agotarse el tiempo gratuito, la interfaz debe reflejar de inmediato el inicio del cobro por minuto y permitir cancelar el viaje restaurando el estado inicial sin errores visuales ni bloqueos.

---

## Navegación
* [Checklists y casos de prueba cross-browser (Excel)](./03-urban-routes-web-uidocsurban-routes-web-tests.xlsx.xlsx)
* [Volver a la descripción general de Urban Routes](../README.md)
