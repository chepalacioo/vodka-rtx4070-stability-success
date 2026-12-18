# Vodka 0.7.7 · RTX 4070 — pruebas de estabilidad exitosas

> **Novedad (18/12/2026): perfil 2 en 1440p / DLSS Quality validado durante ~3 h 51 min acumulados sin crasheos, incluyendo una sesión de casi 3 horas.** Ver [resultados y configuración del perfil 2](#6-perfil-2--qhd-2560--1440-dlss-quality-estabilidad-validada). Las secciones 1–5 conservan el diagnóstico y perfil base histórico.

> **Resultado: ÉXITO REPRODUCIDO ✅** — 17 de diciembre de 2026. Dos sesiones registradas sin cierres inesperados: **1 h 41 min 59 s en total**, con 43,3 y 49,9 FPS promedio estimados en juego. No constituye una garantía de estabilidad permanente.

## 1. Plataforma de prueba

| Componente | Valor |
|---|---|
| GPU | NVIDIA GeForce RTX 4070, 12 GB (12.010 MiB detectados) |
| CPU | AMD Ryzen 5 7600X (6 núcleos / 12 hilos) |
| RAM | 32 GB |
| Sistema | Windows 11, build 26300 |
| Vodka | 0.7.7, build 6a4f304a73eb-20261217013752 |
| Controlador anterior | NVIDIA 610.88 |
| Controlador de las pruebas exitosas | NVIDIA Game Ready 621.47 WHQL (32.0.16.2147) |

## 2. Resultados medidos: dos sesiones independientes

| Indicador | Sesión 1 (madrugada) | Sesión 2 (tarde) |
|---|---:|---:|
| Hora local | 03:33:06–04:33:21 | 17:49:30–18:31:14 |
| Duración total registrada | 60 min 15 s | 41 min 44 s |
| Tiempo de juego estimado | ~51 min | ~39 min |
| Promedio estimado en juego | **43,3 FPS** | **49,9 FPS** |
| Mediana | 41,7 FPS | 50,7 FPS |
| Rango central (P10–P90) | 36,9–51,7 FPS | 38,2–60,0 FPS |
| Mínimo / máximo de muestras | 29,7 / 60,4 FPS | 34,6 / 60,3 FPS |
| VRAM máxima registrada | 10.327 MB | 9.330 MB |
| RAM libre mínima | 9.640 MB | 9.097 MB |
| Muestras de memoria gráfica por encima del presupuesto | 0 | 0 |
| Cierres inesperados registrados | **0** | **0** |
| Resultado | Éxito | Éxito adicional |

**Metodología:** primera sesión: 3.254 líneas, 713 muestras periódicas de FPS y 580 con al menos 1.000 operaciones de dibujo por fotograma. Segunda sesión: 2.419 líneas, 494 muestras de FPS y 471 con el mismo filtro; la media de todas las muestras fue 50,4 FPS. El filtro aproxima el juego efectivo, pero puede incluir escenas de baja carga o excluir escenas de juego; la duración se estima y la media es aritmética entre muestras, no por fotograma. Los extremos son de muestras periódicas, no mínimos instantáneos. Ambas sesiones terminan con `[launcher] Game stopped`, sin reporte de crasheo ni excepción fatal registrados.

En la segunda sesión, el promedio filtrado fue aproximadamente **15,3 % mayor** que el de la primera. Las escenas, recorridos y posibles cambios de carga no fueron controlados de forma idéntica, por lo que esta diferencia no prueba una mejora causal de un ajuste específico. Se observaron advertencias y tirones puntuales, incluido un intervalo de 809,8 ms durante el inicio; una muestra registró dos operaciones descartadas por falta de pipeline. No hubo indicios de saturación sostenida del presupuesto de memoria gráfica (139 resúmenes de memoria, margen mínimo registrado de 1.691 MB).

## 3. Configuración base estable

| Ajuste | Valor |
|---|---|
| Perfil de consola | Series X |
| Resolución de salida | 1920 × 1200 |
| Ray tracing | Hardware (configuración previa documentada) |
| Reescalado | DLSS Ultra Quality |
| Modelo DLSS | Predeterminado (K) |
| Generación de fotogramas | Desactivada al inicio; sin activación registrada |
| MFG Unlocker | Desactivado en la configuración previa |
| Cola de cómputo asíncrono | Desactivada |
| NVIDIA Reflex | Activado |
| Frame Warp | Desactivado |
| Motion blur y profundidad de campo | Desactivados |
| Límite solicitado | 60 FPS |
| Memoria virtual | Administrada por Windows |
| Perfil NVIDIA de shaders | Aplicado |
| Trainer | Se decidió omitirlo durante el diagnóstico; el último registro no acredita de forma independiente su ausencia |

La segunda sesión confirma directamente resolución, modo DLSS, modelo K, Reflex, Frame Warp, Motion Blur, profundidad de campo, límite solicitado, Async Compute desactivado, selección de RTX 4070 y perfil NVIDIA de shaders aplicado. Los demás ajustes proceden de la última configuración previa documentada; no hay un volcado completo de todas las preferencias.

## 4. Historial del diagnóstico: pasos realizados y resultados

1. **Aislamiento inicial (16 de diciembre).** Se actualizó Americas Launcher a v3.4.5 y se probó Vodka 0.7.6. Con el controlador 610.88 se registraron accesos inválidos (`0xC0000005`). También hubo un fallo de lectura/descompresión asociado a datos locales; no se confirmó que fuera la causa de todos los cierres posteriores.
2. **Eliminar variables de terceros.** Se dejaron fuera el trainer y MFG Unlocker para las pruebas de diagnóstico. Se desactivaron Frame Generation y Frame Warp, manteniendo una configuración gráfica conservadora. Las primeras pruebas con Vodka 0.7.7 fueron prometedoras, pero el controlador 610.88 seguía produciendo fallos.
3. **Pruebas de Async Compute.** Se observó un cierre luego de unos 39 minutos con Async Compute activado, y otro luego de unos 11 minutos desactivado. Los fallos incluían el módulo gráfico NVIDIA `nvwgf2umx.dll` con código `0xC0000005`. Desactivar Async Compute por sí solo no resolvió el problema.
4. **Actualización del controlador NVIDIA.** Se pasó de 610.88 a **621.47 WHQL** y se reinició Windows. El nuevo controlador quedó confirmado en ambos registros exitosos. Los fallos anteriores en el módulo del controlador motivaron esta prueba.
5. **Perfil NVIDIA y memoria virtual.** Se aplicó el perfil NVIDIA de shaders; la advertencia de caché desapareció tras ello. El segundo registro confirma que el ajuste del heap de shaders fue aplicado por el programa (valor 0x40000000). Se conservó la memoria virtual administrada por Windows.
6. **Verificación de integridad.** Se compararon los archivos locales de shader-replace con el ZIP disponible: **183/183 coincidencias SHA-256**, sin archivos modificados, faltantes o extras. El ejecutable también coincidía. No fue necesario reemplazarlos; el aviso de shaders se consideró un posible falso positivo. Esta revisión local no verifica la autenticidad del ZIP contra un hash oficial independiente.
7. **Primera validación (madrugada del 17/12).** Aproximadamente 51 minutos efectivos de juego y 60 min 15 s de sesión total sin cierre inesperado. 43,3 FPS promedio estimado.
8. **Segunda validación (tarde del 17/12).** Se mantuvo el controlador 621.47 y el mismo build de Vodka. Arranque con 96 shaders utilizables, 0 rechazados y caché DirectStorage sin registros corruptos. El log registra 41 min 44 s de sesión, 49,9 FPS promedio estimado en juego y 0 cierres inesperados. No se identificaron errores fatales.

**Interpretación:** el cambio de controlador, el perfil NVIDIA y la simplificación de la configuración precedieron dos sesiones exitosas. La evidencia es consistente con una mejora de estabilidad, pero al cambiar varias variables no identifica una causa única ni descarta que pueda reaparecer un fallo.

## 5. Próximas pruebas: calidad frente a rendimiento

Conservar el perfil estable y modificar **una sola variable por prueba**. Usar una ruta o escena comparable, mantener el mismo controlador y registrar FPS, memoria y estabilidad. Si un cambio reduce la estabilidad, restaurar la base antes de seguir.

| Prueba | Único cambio | FPS promedio | VRAM máxima | Duración total | Crasheos | Resultado |
|---|---|---:|---:|---:|---:|---|
| Base 1 (17/12/2026) | Configuración estable | 43,3 | 10.327 MB | 60 min 15 s | 0 | Éxito |
| Base 2 (17/12/2026) | Nueva sesión, ajustes principales coincidentes | 49,9 | 9.330 MB | 41 min 44 s | 0 | Éxito adicional |
| 01 | Resolución de salida | — | — | — | — | Pendiente |
| 02 | Modo DLSS | — | — | — | — | Pendiente |
| 03 | Ajuste individual de calidad | — | — | — | — | Pendiente |

**Criterio de éxito para futuras pruebas:** al menos 45–60 minutos de sesión representativa sin cierres inesperados, verificando que el rendimiento y la calidad visual sean aceptables. La segunda sesión aporta evidencia adicional, aunque su duración individual es inferior a ese objetivo.

---

Este repositorio es una bitácora de pruebas de rendimiento y diagnóstico. No contiene archivos del juego, ejecutables, mods, registros crudos ni rutas personales.


## 6. Perfil 2 — QHD (2560 × 1440), DLSS Quality: estabilidad validada

**Actualización del 18/12/2026:** tres sesiones consecutivas documentadas sin cierres inesperados, con un total aproximado de **3 h 51 min 18 s** de sesión en QHD. La prueba larga superó ampliamente el objetivo de 45–60 minutos. Mantener este perfil como referencia antes de experimentar con nuevos ajustes.

### Configuración reproducible del perfil 2

| Ajuste | Valor |
|---|---|
| Vodka / GPU / controlador | 0.7.7 / RTX 4070 / NVIDIA 621.47 |
| Consola / resolución | Series X / 2560 × 1440 (QHD, llamado 2K) |
| Reescalado | DLSS Quality, modelo predeterminado |
| Ray tracing | Hardware |
| Frame Generation | Desactivado al inicio, sin activación registrada |
| MFG Unlocker / Async Compute / Frame Warp | Desactivados |
| NVIDIA Reflex | Activado |
| Límite de FPS | 60 |
| Motion blur / profundidad de campo | Desactivados |
| VSync / Allow Tearing | Desactivado / Activado |
| DLSS INT8 | Desactivado |
| Presupuestos de streaming y VRAM | Predeterminados, sin límites manuales |
| Preparación de shaders | Completa (full); pipelines perezosos desactivados |
| Alertas de rendimiento | Siempre |
| Detalles de fallos de GPU (DRED) | Activado |
| Memoria virtual | Administrada por Windows |

Los ajustes principales se confirman en el arranque del registro de la sesión larga; el resto se verificó en la configuración local del lanzador (perfil 2 activo). DRED y alertas son herramientas diagnósticas, no reparaciones demostradas.

### Resultados de las pruebas en 1440p

| Sesión (hora local Chile) | DLSS | Duración total | FPS promedio de juego | VRAM máxima registrada (MB) | RAM libre mínima (MB) | Resultado |
|---|---|---:|---:|---:|---:|---|
| Prueba inicial 1 | Ultra Quality | 14 min 02 s | 42,2 | 9.626 | — | Falló: 0xC0000005 |
| Prueba inicial 2 | Ultra Quality | 12 min 16 s | 47,3 | 9.493 | — | Falló: 0xC0000005 |
| 17/12, 20:16:44–20:37:35 | Quality | 20 min 51 s | 39,5 | 8.953 | 9.840 | Éxito |
| 17/12, 20:40:45–21:15:45 | Quality | 35 min | 40,2 | 9.360 | 7.028 | Éxito, uso de mod reportado |
| 17–18/12, ~21:47:11–00:42:38 | Quality | **~2 h 55 min 27 s** | **40,5** | 10.496 | 8.475 | **Éxito extendido** |

### Sesión extendida: detalle técnico

- 2.077 muestras de FPS; promedio general 42,1 FPS. 1.907 muestras con al menos 1.000 draws/frame: promedio aritmético 40,5 FPS. Extremos periódicos: 7,2–60,1 FPS; 85 muestras filtradas por debajo de 30 FPS.
- 491 resúmenes de memoria: RAM máxima del proceso 12.512 MB; VRAM máxima 10.496 MB; margen mínimo del presupuesto gráfico 522 MB. Cero muestras al límite o por encima del objetivo de VRAM; cero rechazos en los contadores de ventanas y pool. El contador interno no_room llegó a 427, por lo que sí se observaron restricciones/reutilización interna, sin agotamiento global registrado.
- 153 advertencias de tirones (hitch); ningún error fatal, 0xC0000005, error ZLIB o pérdida de dispositivo detectado en el registro. Final registrado: Game stopped. No implica fluidez perfecta ni ausencia garantizada de fallos futuros.
- El archivo exportado contiene las últimas 8.000 líneas y comienza después del arranque. Se recuperó el registro local completo para incluir la sesión desde el inicio; la duración se aproxima desde el primer mensaje con hora hasta la detención. Los FPS de juego se estiman con el filtro de draws/frame descrito anteriormente; no equivalen a un benchmark controlado ni a un mínimo instantáneo.

### Diagnóstico y cambios realizados antes del éxito en QHD

1. Se conservó el controlador NVIDIA 621.47 y el perfil NVIDIA de shaders tras las pruebas exitosas a 1920 × 1200.
2. El aumento de resolución a QHD con DLSS Ultra Quality produjo dos cierres alrededor de los 12–14 minutos, en situaciones narrativas similares según el usuario. Los presupuestos de memoria no se saturaron en las mediciones disponibles.
3. Se completó la preparación de 25.985 shaders: 25.758 pipelines, 25.752 en caché, 227 omitidos y 0 recién traducidos. Se examinó además una advertencia de descompresión ZLIB de un bloque de terreno: 20 lecturas locales de comprobación dieron resultados correctos; no se pudo atribuir a ella los cierres.
4. Se cambió DLSS de Ultra Quality a Quality manteniendo QHD. Se habilitaron las alertas de rendimiento y los detalles de fallos de GPU, conservando Frame Generation, Async Compute y MFG Unlocker desactivados.
5. Se realizaron tres sesiones exitosas. En la segunda se reportó uso de GTA6 Master para generar vehículos; se observaron caídas a 25,8 FPS y recuperación posterior, sin cierre inesperado. El registro no identifica por sí mismo las acciones del mod ni certifica su compatibilidad general. No se distribuye el mod.

**Conclusión:** el perfil 2 ofrece evidencia sólida de estabilidad en este PC en las condiciones probadas. Los registros no sustentan la hipótesis de un cierre automático por agotamiento de RAM/VRAM; tampoco descartan restricciones internas o fallos de memoria de otra clase. No es posible aislar un único ajuste como causa de la mejora. Para futuras pruebas, conservar este perfil y duplicarlo en un perfil experimental, modificando una variable por vez y comparando escenas equivalentes.
