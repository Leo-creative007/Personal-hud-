# HUD Cam

App nativa de Android (Kotlin + CameraX) que dibuja un HUD sobre la cámara del móvil y registra métricas en CSV para comparar teléfonos.

## Abrir y ejecutar
1. Abre la carpeta `HudCam` en Android Studio (Koala o más nuevo, JDK 17).
2. Deja que sincronice Gradle (necesita internet la primera vez).
3. Conecta el móvil con depuración USB y pulsa Run. Mínimo Android 10 (API 29).

## Qué muestra el HUD
- Rejilla de tercios, mira central y nivel de horizonte (giro e inclinación).
- ISO, tiempo de exposición, distancia de enfoque y estado del autoenfoque (datos reales de Camera2).
- FPS del sensor, FPS del analizador y milisegundos de proceso por cuadro.
- Histograma de luminancia y luma media.
- Modelo del móvil, lente, resolución de análisis, batería y temperatura.

## Botones
- **Cámara**: alterna trasera y frontal.
- **HUD**: completo, solo rejilla y nivel, apagado.
- **Registrar**: guarda una fila por segundo en `Descargas/HudCam/hudcam_<modelo>_<fecha>.csv`.

## Columnas del CSV
`t_s, modelo, lente, fps_sensor, fps_analisis, proc_ms, iso, exposicion_us, enfoque_dioptrias, af_estado, luma_media, giro_deg, inclinacion_deg, bateria_pct, temp_c, resolucion_analisis`

## Dónde conectar tu visión
`LumaAnalyzer.kt` recibe cada cuadro YUV en un hilo aparte. Sustituye su cuerpo por tu detector y deja que escriba el resultado en `Metrics`. El HUD y el CSV ya miden su costo (`proc_ms`).

## Límites conocidos
- `Cámara` solo usa la trasera y la frontal por defecto. Para probar gran angular o teleobjetivo hace falta elegir la cámara física por id con Camera2Interop.
- El análisis pide 1280x960; si el móvil no lo ofrece, CameraX toma la resolución más cercana.
