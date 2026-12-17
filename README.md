# Vodka 0.7.7 · RTX 4070 — prueba de estabilidad exitosa

> **Resultado: ÉXITO ✅** — sesión del 17 de diciembre de 2026. Se registraron 51 minutos de juego efectivo, 43,3 FPS promedio y ningún cierre inesperado.

## 1. Plataforma de prueba

| Componente | Valor |
|---|---|
| GPU | NVIDIA GeForce RTX 4070, 12 GB |
| CPU | AMD Ryzen 5 7600X (12 hilos) |
| Sistema | Windows 11, build 26300 |
| Vodka | 0.7.7, build 6a4f304a73eb-20261217013752 |
| Controlador | NVIDIA Game Ready 621.47 WHQL |

## 2. Resultados medidos

| Indicador | Valor |
|---|---:|
| Promedio en juego | **43,3 FPS** |
| Mediana | 41,7 FPS |
| Rango central (P10–P90) | 36,9–51,7 FPS |
| Mínimo / máximo de muestras | 29,7 / 60,4 FPS |
| Tiempo de juego efectivo | ~51 min |
| Tiempo total de sesión | 60 min 15 s |
| Cierres inesperados | **0** |
| VRAM máxima registrada | 10.327 MB |
| RAM libre mínima | 9.640 MB |
| Muestras de memoria gráfica por encima del presupuesto | 0 |

**Metodología:** revisión de 3.254 líneas del registro de la sesión (03:33:06–04:33:21, hora local). Se analizaron 713 muestras periódicas de FPS, de las cuales 580 tenían al menos 1.000 operaciones de dibujo por fotograma y se usaron para estimar el rendimiento en juego, excluyendo principalmente pantallas de carga y menús. La media es aritmética entre muestras; los extremos son de muestras, no mínimos instantáneos por fotograma. El registro termina con `[launcher] Game stopped`, sin excepciones no controladas ni reportes de crasheo.

## 3. Configuración base estable

Ajustes de la última configuración documentada antes de la sesión exitosa:

| Ajuste | Valor |
|---|---|
| Perfil de consola | Series X |
| Resolución de salida | 1920 × 1200 |
| Ray tracing | Hardware |
| Reescalado | DLSS Ultra Quality |
| Modelo DLSS | Predeterminado (K) |
| Generación de fotogramas | Desactivada |
| MFG Unlocker | Desactivado |
| Cola de cómputo asíncrono | Desactivada |
| NVIDIA Reflex | Activado |
| Frame Warp | Desactivado |
| Motion blur y profundidad de campo | Desactivados |
| Límite solicitado | 60 FPS |
| Memoria virtual | Administrada por Windows |
| Perfil NVIDIA de shaders | Aplicado |

Los ajustes se basan en los diagnósticos y capturas previos a la prueba; no se dispone de un volcado íntegro del perfil en el último registro. El uso exacto de trainer durante la sesión final no quedó documentado.

## 4. Historial del diagnóstico

- Controlador 610.88: cierres con código 0xC0000005 en el ejecutable, código del juego y módulo gráfico NVIDIA nvwgf2umx.dll.
- Desactivar Async Compute por sí solo no eliminó los cierres.
- Se actualizó a NVIDIA 621.47, se reinició Windows y se aplicó el perfil de shaders NVIDIA.
- La comprobación local de shader-replace contra el ZIP disponible dio 183/183 archivos idénticos por SHA-256, sin faltantes, extras ni diferencias; el ejecutable también coincidía. No se verificó el ZIP contra un hash oficial independiente.
- Con la configuración anterior se completó una sesión de aproximadamente una hora sin crasheos. La mejora es consistente con los cambios, pero no identifica de forma concluyente una causa única.

## 5. Próximas pruebas: calidad frente a rendimiento

Conservar el perfil estable y modificar **una sola variable por prueba**. Usar una ruta o escena comparable, mantener el mismo controlador y registrar FPS, memoria y estabilidad. Si un cambio reduce la estabilidad, restaurar la base antes de seguir.

| Prueba | Único cambio | FPS promedio | VRAM máxima | Duración | Crasheos | Resultado |
|---|---|---:|---:|---:|---:|---|
| Base (2026-12-17) | Ninguno | 43,3 | 10.327 MB | 51 min | 0 | Éxito |
| 01 | Resolución de salida | — | — | — | — | Pendiente |
| 02 | Modo DLSS | — | — | — | — | Pendiente |
| 03 | Ajuste individual de calidad | — | — | — | — | Pendiente |

**Criterio de éxito:** al menos 45–60 minutos de sesión representativa sin cierres inesperados, verificando que el rendimiento y la calidad visual sean aceptables. Una sola sesión estable no garantiza estabilidad permanente.

---

Este repositorio es una bitácora de pruebas de rendimiento y diagnóstico. No contiene archivos del juego, ejecutables, mods, registros crudos ni rutas personales.
