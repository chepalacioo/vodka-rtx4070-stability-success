# Vodka 0.7.7 · RTX 4070 — pruebas de estabilidad exitosas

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
