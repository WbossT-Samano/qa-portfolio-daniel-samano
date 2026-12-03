# Gasazoo — Caso de Estudio QA: Videojuego Móvil Android con Economía Real

**QA Engineer:** Daniel Sámano · **Web Oficial:** [gasazu.com](https://gasazu.com/)  
**Producto:** Videojuego móvil *idle / merge* de colección para Android, con economía virtual y retiros de dinero real.  
**Rol:** QA Engineer (diseño de pruebas, ejecución, validación de datos, análisis de causa raíz y verificación de regresiones).  
**Periodo y Estado:** Septiembre 2026 – Actualidad · Beta cerrada, en preparación para distribución en tienda.

> **Nota de Confidencialidad:** Este documento describe **proceso y comportamiento**, no implementación. No incluye código fuente, credenciales, endpoints privados ni el detalle interno del modelo de datos.

---

## 1. Stack y entorno real de pruebas

### Cliente
| Elemento | Detalle |
| :--- | :--- |
| **Motor** | Unity 2022.3 LTS (C#) |
| **Plataforma** | Android (API 24+), compilación IL2CPP con arquitecturas ARMv7 + ARM64 |
| **UI** | UI por código (runtime) y generación de escena vía herramienta interna del editor |
| **Servicios en cliente** | Autenticación, base de datos remota, compras integradas en la app, mediación de anuncios con verificación *server-side* |
| **Localización** | Español / Inglés (conmutables en caliente) |

### Backend
| Elemento | Detalle |
| :--- | :--- |
| **Plataforma** | Backend-as-a-Service con base de datos relacional (PostgreSQL) |
| **Autenticación** | Auth gestionada por el proveedor (sesión + JWT) |
| **Lógica de negocio** | Funciones *serverless* (Deno) + funciones almacenadas en base de datos |
| **Seguridad de datos** | Políticas de acceso a nivel de fila (RLS) y permisos por rol; escrituras de saldo exclusivamente en servidor |
| **Integraciones** | Verificación de recibos de compra, postbacks de anuncios, verificación de integridad de dispositivo, pagos a terceros |

### Herramientas de depuración y prueba
- **Unity Editor:** consola de errores, inspección de escena en ejecución, modo Play, *PlayerPrefs*.
- **Logcat / ADB:** lectura de logs del dispositivo y despliegue de builds.
- **Consola SQL del proveedor:** verificación directa de estado de datos, integridad y permisos.
- **Panel administrativo web (React):** revisión de usuarios, saldos, retiros y recompensas de anuncios.
- **Pruebas de API:** peticiones HTTP manuales para validar respuestas de funciones serverless sin pasar por el cliente.
- **Simulación numérica (Python):** modelos de progresión, economía y calibración.
- **Procesamiento de assets (Python/Pillow):** normalización y recorte de imágenes para probar el pipeline de importación.

### Dispositivos
- Editor de Unity para pruebas funcionales rápidas.
- Build instalada en dispositivo físico Android para validar ciclo de vida, layouts y anuncios.

---

## 2. Módulos y flujos probados

| # | Módulo | Qué se validó |
| :---: | :--- | :--- |
| 1 | **Registro / Login** | Alta de cuenta, inicio de sesión, restauración de sesión, cierre de sesión |
| 2 | **Onboarding** | Tutorial de primer arranque, reapertura manual, persistencia de "ya visto" |
| 3 | **Guardado en nube** | Persistencia de perfil, saldos, inventario y estado del zoológico entre sesiones |
| 4 | **Ciclo de juego** | Apertura de contenedores, crecimiento de animales, exhibición, cuidado |
| 5 | **Economía** | Balances múltiples, fuentes y sumideros, topes diarios, consistencia de saldos |
| 6 | **Inventario y fusión** | Regla de fusión por rareza, conteo agregado, bloqueo por cantidad insuficiente |
| 7 | **Zoológico** | Slots por nivel, exhibición desde slots vacíos, ingresos por animal, resumen de producción |
| 8 | **Anuncios recompensados** | 7 tipos de recompensa, verificación server-side, enfriamientos, entrega exacta |
| 9 | **Pase de temporada** | Misiones, puntos, reciclado de misiones, reclamo de recompensas |
| 10 | **Torneos** | Divisiones por nivel, inscripción, ranking, premios, corona |
| 11 | **Ranking / Salón de la Fama** | Consultas públicas, ordenamiento, estados vacíos |
| 12 | **Retiros** | Mínimo, escalera de comisiones, verificación telefónica, límite diario |
| 13 | **Internacionalización** | Conmutación ES/EN en caliente sobre todas las pantallas |
| 14 | **Perfil y ajustes** | Edición de nombre (bloqueada + renombrado con costo), sonido, enlaces legales |
| 15 | **Manejo de errores** | Mensajes accionables en toda acción imposible (26+ puntos de error) |
| 16 | **Rendimiento** | Tiempo de arranque, llamadas de red redundantes, peso de assets |

**Transversales:** responsividad, ciclo de vida Android (pausa/reanudación), manejo de conexión, persistencia tras cierre forzado.

---

## 3. Siete bugs reales encontrados, resueltos y verificados

### Bug 1 — Todos los botones estáticos del menú no hacían nada
- **Capa:** UI/UX · **Severidad:** Alta
- **Síntoma:** En el perfil, los botones de idioma, términos, privacidad y salida no producían efecto; el juego parecía congelado en esas acciones.
- **Causa raíz:** Los manejadores se registraban durante la **construcción de la escena en el editor**, y ese registro no se persiste al guardar la escena. En ejecución los botones quedaban sin acción.
- **Fix:** Componente serializado que engancha la acción en tiempo de ejecución.
- **Regresión:** Se auditaron **todos** los botones creados en tiempo de edición (5 afectados) y se añadió una verificación de escena que confirma que no queda ninguno sin acción.

---

### Bug 2 — El tutorial nunca se mostraba
- **Capa:** UI + ciclo de vida de Unity · **Severidad:** Crítica (bloquea el onboarding)
- **Síntoma:** En una cuenta nueva no aparecía el tutorial, y el botón "Cómo jugar" tampoco abría nada.
- **Causa raíz:** Dos fallos encadenados:
  1. La búsqueda del panel ignoraba objetos **inactivos** (y el panel nacía oculto), por lo que siempre devolvía nulo.
  2. Al corregir lo anterior, el panel se **auto-ocultaba** en su propio callback de inicialización, justo después de ser mostrado.
- **Fix:** Búsqueda que incluye objetos inactivos + bandera de "ya abierto" que impide que el callback lo esconda.
- **Regresión:** Se probó el flujo de primer arranque y la apertura manual desde el menú, ambos con el panel ya inicializado y sin inicializar.

---

### Bug 3 — El perfil mostraba un nivel de zoológico incorrecto
- **Capa:** Datos / binding de UI · **Severidad:** Alta (afecta confianza del jugador)
- **Síntoma:** El jugador tenía el zoológico en nivel 3, pero la interfaz mostraba "Nivel 1".
- **Causa raíz:** La etiqueta estaba enlazada a un **campo distinto** del esperado (nivel de temporada en lugar de nivel de zoológico). No era un problema de caché ni de sincronización.
- **Fix:** Enlazar el campo correcto y mostrar ambos valores con etiquetas explícitas para eliminar la ambigüedad.
- **Regresión:** Comparación directa del valor mostrado contra el estado real en base de datos, para varios niveles.

---

### Bug 4 — La fusión se bloqueaba teniendo animales suficientes
- **Capa:** Lógica de negocio / UI · **Severidad:** Alta (rompe el núcleo del juego)
- **Síntoma:** Con más de 9 animales de la misma rareza repartidos en especies distintas, el botón decía "no tienes suficientes".
- **Causa raíz:** Divergencia cliente/servidor. El servidor fusionaba **por rareza** (correcto), pero el contador del cliente agrupaba **por especie**, por lo que bloqueaba la acción antes de llegar al servidor.
- **Fix:** El cliente calcula el total agregado por rareza antes de habilitar la acción.
- **Regresión:** Fusión con animales mezclados de varias especies, y validación de que el servidor consume exactamente 9.

---

### Bug 5 — El pase de temporada era matemáticamente incompletable
- **Capa:** Diseño / economía (validación por simulación) · **Severidad:** Crítica
- **Síntoma:** Ningún jugador podía alcanzar el nivel máximo del pase, aunque jugara indefinidamente.
- **Causa raíz:** La curva de puntos exigía ~3× más de lo que el contenido permitía obtener: cada misión se asignaba **una sola vez por cuenta** y el conjunto completo de misiones rendía mucho menos que el máximo del pase.
- **Fix:** Misiones reciclables (con rotación por antigüedad para evitar farmeo de la más fácil) + recalibración de la curva.
- **Regresión:** Modelo de simulación con tres perfiles de jugador (alto, medio, bajo) para confirmar que el objetivo es alcanzable en una ventana de tiempo razonable.

---

### Bug 6 — Se podía verificar el mismo teléfono en varias cuentas
- **Capa:** Backend / seguridad · **Severidad:** Crítica (riesgo financiero directo)
- **Síntoma:** El mismo número telefónico podía quedar "verificado" en N cuentas, habilitando N retiros.
- **Causa raíz:** Ausencia de unicidad sobre el identificador telefónico y de normalización del formato, lo que además permitía evadir la validación escribiendo el mismo número con distinto formato.
- **Fix:** Restricción de unicidad a nivel de base de datos + normalización del número al escribirlo + mensaje de error claro.
- **Regresión:** Intento de verificación duplicada (bloqueado), verificación del mismo número con distinto formato (bloqueado) y verificación normal (permitida).

---

### Bug 7 — El arranque tardaba varios segundos
- **Capa:** Rendimiento · **Severidad:** Media (afecta retención)
- **Síntoma:** La app tardaba en estar lista; en dispositivo físico se percibía especialmente al abrir secciones.
- **Causa raíz:** Dos patrones de consumo redundante:
  1. La misma tabla de **datos estáticos** se solicitaba en **cuatro** pantallas distintas al abrirse.
  2. El arranque ejecutaba sus peticiones de red **en serie**, sumando latencias.
- **Fix:** Caché en memoria con deduplicación de peticiones concurrentes para los datos estáticos; arranque en paralelo de las peticiones independientes; reducción del peso de assets gráficos (~50%).
- **Regresión:** Comparación de llamadas de red antes/después y verificación de que el estado sigue siendo correcto tras invalidar caché.

---

## 4. Pruebas negativas, *edge cases* y decisiones de QA

### 4.1 Anuncio recompensado que no entrega nada
- **Escenario:** El jugador ve el anuncio completo, pero la recompensa llega por *postback* del servidor de anuncios y ese callback no ocurre (entorno de pruebas o red inestable).
- **Riesgo:** El jugador percibe "pagué con mi tiempo y no recibí nada".
- **Decisión de QA:** Se separó el problema en dos capas: (a) en el editor el SDK de anuncios **no existe**, así que se documentó una ruta de simulación **exclusiva para cuentas de administrador**, nunca incluida en la build; (b) se exigió que el mensaje al jugador nunca prometa la recompensa antes del callback, y que el cierre anticipado del anuncio **no** otorgue nada.
- **Validación:** Se probó el cierre anticipado, el corte de red durante el anuncio y el reintento inmediato (enfriamiento).

### 4.2 Doble interacción y concurrencia
- **Escenario:** Doble toque rápido en "fusionar", en "reclamar" o en "retirar"; dos peticiones simultáneas para consumir los mismos animales.
- **Riesgo:** Duplicación de recompensas o consumo parcial.
- **Decisión de QA:** Se validó que el servidor serializa la operación (bloqueo de fila) y que el cliente deshabilita el botón durante la petición. Se probó explícitamente el caso de "consumo parcial" forzando concurrencia.
- **Validación:** Una sola recompensa por acción, sin estados intermedios inconsistentes.

### 4.3 Ciclo de vida Android: matar la app a mitad de una acción
- **Escenario:** Cerrar la aplicación durante un anuncio, durante un retiro y durante una fusión.
- **Riesgo:** Recompensa duplicada o estado corrupto (saldo negativo, animal "fantasma").
- **Decisión de QA:** El criterio de aceptación fue que **toda acción económica sea idempotente en servidor**; la app no debe ser la fuente de verdad.
- **Validación:** Cerrar y reabrir en los tres escenarios, verificando saldos e inventario contra la base de datos.

### 4.4 Estados vacíos y límites
- **Escenarios probados:** Jugador sin animales, sin adultos disponibles, con el mínimo de retiro incompleto, con el pase al máximo, con el zoológico en su nivel tope, y con todas las misiones reclamadas.
- **Decisión de QA:** Cada estado vacío debe **explicar el siguiente paso**, no mostrar una pantalla en blanco ni un error técnico.
- **Validación:** Revisión uno a uno de los 26+ puntos de error del cliente para confirmar mensajes accionables.

### 4.5 Integridad de dispositivo (anti-emulador / anti-root)
- **Escenario:** Dispositivo emulado o rooteado operando varias cuentas.
- **Riesgo:** Retiros desde cuentas no legítimas.
- **Decisión de QA:** Verificar que el veredicto de integridad se **registre** por cuenta y que la política sea **no destructiva** durante la beta (se registra, no se bloquea) para no expulsar testers legítimos con builds sideload.
- **Validación:** Prueba de degradación (veredicto no disponible, error de red, dispositivo sin soporte) confirmando que la app no se cae y que el retiro mantiene su validación independiente.

---

## 5. Métricas e hitos

Todo lo que sigue es **verificable en el repositorio o en los registros del proyecto**:

| Métrica | Valor |
| :--- | :--- |
| **Módulos de UI cubiertos por pruebas** | **16** |
| **Especies del catálogo validadas** | **24** (6 por rareza) |
| **Assets gráficos normalizados** | **48** (foto completa + recorte de rostro por especie) |
| **Puntos de error del cliente revisados** | **26+** (todos con mensaje accionable) |
| **Incidencias documentadas y resueltas** | **Más de 15** |
| **Reducción de peso de assets** | **≈50%** (medido antes/después) |
| **Llamadas de red redundantes eliminadas** | **4 → 1** por sesión |
| **Modelos de simulación construidos** | **4** (economía, pase, progresión, auditoría de fuentes) |
| **Fuentes y sumideros de la economía auditados** | **10 fuentes / 7 sumideros** |

### Alcance no cuantificado (transparencia metodológica)
- **Número exacto de builds probadas:** sin métrica exacta (no se llevó contador).
- **Número exacto de casos de prueba ejecutados:** sin métrica exacta.
- **Cobertura de código automatizada:** no aplica; las pruebas fueron **manuales y dirigidas por datos**.
- **Número de dispositivos distintos:** sin métrica exacta (editor + dispositivo físico Android).

---

## 6. Enfoque de trabajo (resumen metodológico)

1. **Reproducir antes de tocar:** todo bug se reportaba con escenario, resultado esperado y resultado real.
2. **Validar la causa raíz, no el síntoma:** varios bugs "de UI" tenían origen en datos o en el ciclo de vida del motor.
3. **Contrastar cliente contra servidor:** en economía, el servidor es la única fuente de verdad; cada discrepancia se investigó en ambos lados.
4. **Simular antes de calibrar:** las decisiones de economía y progresión se validaron con modelos numéricos antes de escribir una sola línea.
5. **Regresión explícita:** cada fix se cerró con el caso que lo originó **y** con los casos vecinos que podía romper.
6. **Automatizar solo lo repetible:** herramientas internas de simulación y de normalización de assets, en lugar de pruebas frágiles de UI.

---

## Navegación
- [Sitio oficial del proyecto (gasazu.com)](https://gasazu.com/)
- [Volver al Portafolio Principal de QA](../README.md)
