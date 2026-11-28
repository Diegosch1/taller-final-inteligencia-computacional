# Registro de cambios y verificaciones

Este documento registra, en orden cronológico, cada cambio hecho al entorno y cada verificación realizada. Los archivos originales del docente están respaldados en `respaldo_original/` (con `SHA1SUMS.txt`).

---

## Fase 1 — Inspección (24/11/2026)

Ver `INFORME_INSPECCION.md`. No se modificó ningún archivo del docente.

## Fase 2 — Configuración del entorno (24/11/2026)

### 2.1 Cambios en `BizHawk-2.3.1/BizHawk-2.3.1/config.ini`

| Clave | Antes | Después | Motivo |
|---|---|---|---|
| `DispMethod` | `2` (Direct3D 9) | `1` (GDI+) | Mitigar las pantallas azules: evitar la ruta Direct3D 9/SlimDX con el controlador de la GPU actual |
| `SoundEnabled` | `true` | `false` | Mitigación (evitar el controlador de audio) y menor carga; el sonido no interviene en el algoritmo |

El original está en `respaldo_original/config.ini`. Después de estos cambios se hicieron cuatro ejecuciones del emulador y **no hubo pantallas azules**.

### 2.2 Incidencia técnica corregida: ruta de la ROM

En los primeros intentos el emulador arrancaba sin ROM (`gameinfo.getromname() = "Null"`). El diagnóstico mostró que el error no era del emulador sino de la línea de comandos del asistente: las barras invertidas de la ruta se escapaban mal. Se corrigió generando las rutas con `cygpath -w`.

Comando de lanzamiento reproducible (PowerShell):

```powershell
& ".\BizHawk-2.3.1\BizHawk-2.3.1\EmuHawk.exe" "--lua=C:\ruta\al\script.lua" "C:\ruta\a\la\rom.sfc"
```

### 2.3 Creación de los estados iniciales (escenarios A y B)

- Script: `trabajo/estados/crear_estados.lua`. Arranca una partida nueva usando **solo pulsaciones de mando** (Start/A, izquierda o derecha en el mapa y A para entrar), sin escribir en la memoria.
- Lección técnica: `emu.frameadvance()` no puede llamarse dentro de `pcall` en BizHawk/NLua (cede el control al emulador). El primer intento falló por esto y se corrigió.

| Archivo | Nivel | Nivel interno (`$13BF`) | X inicial | Tiempo del reloj | Ancho (`$5E` × 256) |
|---|---|---|---|---|---|
| `escenarioA_YI1.State` | Yoshi's Island 1 (1-1) | `0x29` | 16 | 300 | 5120 px |
| `escenarioB_YI2.State` | Yoshi's Island 2 (1-2) | `0x2A` | 16 | 400 | 5120 px |
| `overworld_inicio.State` | Mapa, partida nueva | — | — | — | — |

Evidencia visual: `trabajo/estados/escenarioA_YI1_inicio.png`, `escenarioB_YI2_inicio.png` y `*_mapa.png`.

### 2.4 Verificación de observación, control y rendimiento (`trabajo/estados/sonda_fase2.lua`)

| Prueba | Escenario A (YI1) | Escenario B (YI2) |
|---|---|---|
| Control: mantener «Derecha» 120 fotogramas | ΔX = +62 px | ΔX = +138 px |
| Percepción (copia literal de `getTile`/`getSprites` del docente) | 2 bloques, 1 celda con enemigo, 1 sprite activo | 13 bloques, 0 celdas con enemigo, 1 sprite activo |
| 600 fotogramas sin limitador (`emu.limitframerate(false)`) | 1,08 s de CPU | 1,10 s de CPU |

- La percepción funciona y entrega la rejilla de 13 × 13 que usa la red. **Limitación observada:** en YI1 el suelo no aparece como bloque. El script original solo marca como sólido el byte de bloque igual a `1`, así que no todos los tipos de terreno se reconocen. Se documenta como limitación del material original y no se modifica.
- Rendimiento: unos 550 fotogramas por segundo sin limitador (≈ 9 veces el tiempo real), usando un solo núcleo de CPU.

### 2.5 Verificación de la detección de nivel completado

Para verificar el detector (y **solo** con ese fin), la sonda colocó a Mario 700 px antes del final del nivel escribiendo su coordenada X (`$94`) y lo hizo avanzar hacia la derecha. Este teletransporte **no se usa en el entrenamiento** ni en ningún resultado.

| Indicador de RAM | Comportamiento observado (igual en ambos niveles) |
|---|---|
| `$1493` (temporizador de fin de nivel) | Pasa de 0 a 255 al cruzar los postes de meta y luego desciende |
| X de Mario al activarse | **4824** en YI1 y **4824** en YI2 |
| `$0DD5` | Vale 1 al salir del nivel |
| `$0100` (modo de juego) | Pasa de `0x14` (nivel) a `0x0C` (carga del mapa) |

Evidencia: `trabajo/estados/escenarioA_YI1_meta.png` y `escenarioB_YI2_meta.png` (Mario atravesando la meta).

**Criterio adoptado:** se considerará *nivel completado = Sí* solo si `$1493 > 0` durante la evaluación de un individuo.

**Consecuencia para la función de fitness:** el umbral original del docente (`rightmost > 4816` → +1000) queda 8 px antes de la meta real (4824) en ambos niveles. Por tanto la función de fitness **original puede conservarse sin cambios** en los dos escenarios. La meta real (`$1493`) se registrará aparte como indicador de nivel completado.

### 2.6 Monitoreo del hardware: capacidades verificadas

| Magnitud | Fuente | ¿Disponible? |
|---|---|---|
| Temperatura de GPU, uso y potencia | `nvidia-smi` | Sí (lectura de prueba: 55 °C, 0 %, 51 W) |
| Uso de CPU y RAM | Python `psutil` 7.2.2 | Sí |
| Temperatura de CPU | WMI `MSAcpi_ThermalZoneTemperature` | **No** (acceso denegado sin permisos de administrador). Alternativa: que el usuario tenga abierto HWiNFO o el monitor de MSI durante el entrenamiento |
| Gráficos y tablas | `matplotlib` 3.10.1, `pandas` 3.0.6 | Sí |

### 2.7 Cambio adicional en `config.ini` (Fase 3)

| Clave | Antes | Después | Motivo |
|---|---|---|---|
| `DisplayMessages` | `true` | `false` | Los mensajes en pantalla del emulador ("Loaded state…", uno por individuo) tapaban el juego en las capturas de escritorio |

---

## Fase 3 — Copias de trabajo y prueba pequeña (24/11/2026)

### 3.1 Cómo se generan las copias de trabajo

Los scripts de los escenarios **no se editan a mano**. Los produce `trabajo/construir_escenarios.py` a partir del `NEATEvolve.lua` **original**. El generador comprueba primero que el original no ha cambiado (SHA-1 `a8f9650c…`). Después aplica cada cambio como un reemplazo exacto verificado con `assert`, y cada cambio queda marcado en el Lua con una etiqueta `[MOD-n]`. El diff completo está en `trabajo/diff_original_vs_escenarioA.patch`: solo se cambiaron **17 líneas** del original y el resto son líneas añadidas.

| Archivo | Ubicación de trabajo |
|---|---|
| `apellido1_apellido2_escenarioA.lua` + `escenarioA_YI1.State` | `trabajo/escenarioA/` |
| `apellido1_apellido2_escenarioB.lua` + `escenarioB_YI2.State` | `trabajo/escenarioB/` |

Los dos scripts solo difieren en el bloque de configuración (escenario, nivel, estado inicial y etiqueta). Cada escenario guarda sus resultados en su propia carpeta.

### 3.2 Modificaciones respecto al original

| Etiqueta | Cambio | Por qué |
|---|---|---|
| `[MOD-1]` | Bloque de parámetros editables (población, límites de generaciones y minutos, semilla, modo turbo, reanudación, checkpoints, generaciones extra tras completar el nivel) y archivo opcional `config_override.lua` | Lo exige el enunciado: modificar parámetros sin tocar el código y reproducir las ejecuciones (`math.randomseed`) |
| `[MOD-2]` | Detección de la ROM por subcadena "Super Mario World" (excluye "Yoshi's Island") | El nombre exacto "Super Mario World (USA)" no coincide con la ROM disponible (Fase 1) |
| `[MOD-3]` | Error explícito si falta el estado inicial | `savestate.load` falla en silencio (Fase 1) |
| `[MOD-4]` | Población = `POBLACION` (300 por defecto, igual que el original); generación mostrada desde 1 | El enunciado numera desde la generación 1; internamente se mantiene la numeración original (los archivos `backup.N` conservan N desde 0) |
| `[MOD-5]` | Detección real de meta con `$1493`; al detectarla termina la evaluación | Registrar «¿Completó el nivel?» con evidencia. **La fórmula del fitness no cambia**: la meta (X = 4824) ya supera el umbral original de 4816 |
| `[MOD-6]` | Registro de métricas (`metricas_genomas.csv`, `metricas_generaciones.csv`, `estado_entrenamiento.txt`, `eventos.log`), capturas automáticas, sello de fecha/usuario, checkpoint periódico, parada segura por `DETENER.txt`, límite de tiempo | Métricas y evidencias exigidas; protección del progreso y del hardware |
| `[MOD-7]` | Modo `reproducir`: carga una población, ejecuta el mejor individuo una vez **sin mutación ni selección** y registra resultado y trayectoria | Vídeo del mejor individuo y prueba de generalización (A → B) |
| `[MOD-8]` | Reanudación automática desde `checkpoint.pool` y checkpoint al final de cada generación | No perder el progreso si se interrumpe |
| `[MOD-9]` | Lectura de los genes por líneas en `loadFile` | **Defecto del original en este entorno** (ver 3.3) |

**No se modificó:** la percepción (`getInputs`), la red (`evaluateNetwork`), la especiación, el cruce, las mutaciones, la selección (`newGeneration`), la función de fitness ni ningún parámetro NEAT.

### 3.3 Defectos de BizHawk 2.3.1 (motor NLua) descubiertos y corregidos

Ambos se diagnosticaron con scripts mínimos (`trabajo/prueba_pequena/depuracion/mini.lua`) antes de corregir nada.

1. **Leer más allá del fin de archivo lanza un error** en lugar de devolver `nil`, tanto con `f:lines()` como con `read("*line")`. Esto rompía la lectura de `estado_entrenamiento.txt` al reanudar. Corrección: leer el archivo completo con `read("*a")` y separarlo en líneas.
2. **`read("*number")` interpreta la línea completa como un único número.** La línea de un gen (`1000001 171 1 12 0`) provoca un error. Por eso el `loadFile` original, que también usa el botón **Load** del docente, **no podía recargar ninguna población** en este entorno. Corrección `[MOD-9]`: leer la línea y separar los cinco campos. Verificado: se cargaron los 300 genomas de un checkpoint real.
3. Dentro de `pcall`/`xpcall` no puede ejecutarse nada que ceda el control al emulador (`emu.frameadvance`, `savestate.load`): el error aparece como un valor de tipo función. Esto solo afecta a la depuración.

### 3.4 Herramientas de soporte

| Archivo | Función |
|---|---|
| `trabajo/ejecutar_escenario.ps1 -Escenario A\|B` | Lanza BizHawk con la ROM y el script, y arranca el monitor ligado a ese proceso (`--pid`). Aparta un `DETENER.txt` antiguo y escribe el usuario/equipo para el sello |
| `trabajo/detener_escenario.ps1 -Escenario A\|B` | Parada segura: crea `DETENER.txt`; el script guarda el checkpoint al terminar el individuo en curso |
| `trabajo/monitor_hardware.py` | Cada 10 s registra CPU, RAM, CPU/RAM de EmuHawk y temperatura/uso/potencia de la GPU (`hardware_log.csv`). Si la GPU pasa de 83 °C en 3 lecturas seguidas o la RAM pasa del 90 %, crea `DETENER.txt`. Atiende las solicitudes de captura del escritorio |

Correcciones durante las pruebas: (a) un monitor anterior se «enganchaba» a la siguiente ejecución, por lo que ahora sigue solo el PID lanzado; (b) el uso de CPU de EmuHawk siempre daba 0 %, porque psutil exige reutilizar el objeto `Process`.

### 3.5 Pruebas realizadas (carpeta `trabajo/prueba_pequena/`, separada de los entrenamientos reales)

| # | Prueba | Configuración | Resultado real |
|---|---|---|---|
| 1 | Humo | A, población 20, 2 generaciones | Correcto en 7 s; detectó un defecto en el sello de usuario, ya corregido |
| 2 | Coste real por generación | A, población 300, 2 generaciones | Gen 1: **≈ 30 s**; gen 2: ≈ 18 s (los supervivientes no se reevalúan). Fitness máx. 26 |
| 3 | Reanudación desde fin de generación | A, límite elevado a 3 | Cargó el checkpoint y evaluó la gen 3 (fitness máx. **206**); tiempo acumulado 49 s → 70 s. Antes de las correcciones 3.3 falló, y así se descubrieron los dos defectos |
| 4 | Parada segura a mitad de generación | B, población 300, `DETENER.txt` a los 45 s | Se detuvo de forma ordenada tras 256 de 300 individuos, con checkpoint guardado. En la gen 1 ya hubo un individuo con fitness 583,5 (YI2 empieza en terreno llano) |
| 5 | Reanudación a mitad de generación | B, límite 1 | Evaluó solo los 44 individuos restantes (256 + 44 = 300) y cerró la gen 1. El `DETENER.txt` usado se renombró automáticamente |
| 6 | Reproducción del mejor individuo | A, modo `reproducir`, sin turbo | Fitness almacenado 206 → medido **205,5**, misma trayectoria (X máx. 469, muere en el fotograma 376). La diferencia de 0,5 se debe a que el `playTop()` original adelanta el contador un fotograma. El `checkpoint.pool` quedó **intacto** (SHA-1 igual) |

Hardware durante las pruebas: GPU ≤ 52 °C, CPU total ≤ 18 %, EmuHawk ≤ 311 MB de RAM. No hubo pantallas azules (el registro de eventos sigue limpio).

### 3.6 Limitaciones conocidas

- Los individuos supervivientes de cada especie no se reevalúan (comportamiento original), así que el «fitness promedio de la generación» incluye su fitness almacenado.
- El tiempo de entrenamiento se mide como tiempo real con el script activo (incluye pausas del emulador si las hubiera).
- Si el script Lua se detiene por un error, el emulador queda abierto y el error se ve en la consola Lua. El progreso hasta el último checkpoint (como mucho 5 minutos o una generación) se conserva.
- Las capturas de escritorio muestran lo que haya en pantalla (resuelto en la Fase 5: ver 5.4).

---

## Fase 4 — Entrenamiento del escenario A (24/11/2026, 15:28–19:29)

- Script: versión v1 (copia exacta en `trabajo/escenarioA/version_usada_en_entrenamiento/`, SHA-1 `de269cd2…`, junto con el generador v1).
- Configuración: valores por defecto del script (población 300, semilla 20261124, máximo 100 generaciones, máximo 240 min, parada 10 generaciones después de completar el nivel). Único ajuste: `AUTO_SALIR = true` en `config_override.lua`.
- Sin interrupciones ni reanudaciones. Terminó por el **límite de tiempo (240 min)** a mitad de la generación 36 (102 de 300 individuos); la última generación completa es la 35.
- Hardware: GPU ≤ 57 °C; RAM del sistema ≤ 61,5 %; la memoria de EmuHawk creció de forma gradual hasta 3,1 GB; sin pantallas azules.
- Velocidad efectiva medida: unos 350 fotogramas por segundo, estable durante toda la ejecución.

## Fase 5 — Optimización, generalización y entrenamiento del escenario B (24/11/2026)

### 5.1 Análisis de tiempos (`trabajo/pruebas/benchmark_velocidad.lua`)

| Carga por fotograma (modo turbo) | fps |
|---|---|
| Emulación pura | 521 |
| + marcador y sello (`gui.*`) | 460 |
| + recorrido `measured/total` del original | 444 |
| + percepción cada 5 fotogramas | 421 |
| Carga NEAT típica sin dibujo | 492 |
| `client.frameskip(9)` | 421 (sin efecto) |

`client.invisibleemulation` no existe en BizHawk 2.3.1. Se descartaron, por afectar a la validez de la comparación, la población de 150, el cambio del criterio de parada y el límite de 120 min. También se descartó sembrar B con individuos de A (sería aprendizaje por transferencia). Por decisión del usuario solo se aplicaron las optimizaciones 1 y 2.

### 5.2 `[MOD-10]` Dibujo condicional (optimizaciones 1 y 2)

- En entrenamiento con turbo, el marcador y el sello solo se dibujan durante 1500 fotogramas tras cada solicitud de captura, cuando Mario está cerca de la meta (X > 4600), y siempre en modo reproducir o sin turbo. El recorrido `measured/total` solo se calcula cuando se dibuja.
- La captura del emulador se toma cuando el marcador lleva al menos 2 fotogramas dibujado. La del cruce de meta es inmediata, porque el marcador ya está activo cerca de la meta.
- Las capturas finales (parada y reproducción) se toman después del bucle, esperando hasta 10 s a que el monitor capture el escritorio.
- **Verificación de equivalencia:**
  - El núcleo NEAT (41 funciones, de `getPositions` a la lógica de generaciones) tiene el **mismo SHA-1** (`a7380e5b…`) en v1 y v2.
  - `loadFile`, `writeFile`, `playTop` y `nextGenome` son idénticas.
  - Una generación completa de B con v2 dio **exactamente** los mismos resultados que con v1: 16 509 fotogramas, suma de fitness 4215,5, máximo 583,5 y promedio 14,1.
  - Velocidad: 375 frente a 312 fps (**+20 %**).

### 5.3 `[MOD-11]` Sincronización de fase al reproducir y al reanudar (defecto del original)

- **Síntoma:** al reproducir el mejor individuo de A (fitness almacenado 4641,5) con `playTop()`, obtuvo 285 y murió en X = 445. Registro: `trabajo/generalizacion/intento1_sin_MOD11_*`.
- **Causa:** `playTop()` y `loadFile()` originales llaman a `initializeRun()` y después hacen `pool.currentFrame = pool.currentFrame + 1` **sin emular ningún fotograma**. En el entrenamiento, el contador vale 1 después de un fotograma emulado. Como la red solo se evalúa cuando `pool.currentFrame % 5 == 0`, el desfase hace que decida un fotograma antes y cambie toda la trayectoria. En la prueba de la Fase 3 la diferencia fue invisible, porque se trataba de una red muy simple (206 frente a 205,5).
- **Corrección:** tras `playTop()` (modo reproducir) o `loadFile()` (reanudación) se reinicia el intento con la misma fase que en el entrenamiento: `initializeRun()`, contador = 1 y un fotograma emulado. Ninguna función original se modifica.
- **Verificación:** el control (mejor de A en su propio nivel) dio **fitness 4641,5, X = 4824 y 2365 fotogramas, nivel completado**, idéntico al registro del entrenamiento.
- **Impacto en los resultados:** A no se reanudó ni una vez durante el entrenamiento, así que sus resultados no se ven afectados. En B, cualquier reanudación usará ya la fase correcta.

### 5.4 Capturas de escritorio con el emulador al frente

En una prueba, la captura de escritorio registró otra aplicación del usuario que tapaba el emulador. Ahora `monitor_hardware.py` coloca temporalmente por encima las ventanas del proceso EmuHawk (juego, consola Lua y formulario de fitness), **sin quitar el foco**, captura y las devuelve a su estado normal. Verificado en `trabajo/generalizacion/capturas/20261124_194813_*_escritorio.png`.

### 5.5 Prueba de generalización A → B (`trabajo/generalizacion/`)

- **Individuo:** mejor genoma de la población final de A (`poblacion_final_A.pool`, copia byte a byte de `escenarioA/checkpoint.pool`, SHA-1 `2A29A0D8…`): especie 33, genoma 1, fitness almacenado 4641,5.
- **Modo reproducir:** sin mutación, cruce ni selección. La población quedó **sin cambios** (SHA-1 verificado antes y después).
- **Resultado en YI2:** **fitness 69**, X máxima = **141** (la meta está en 4824), 144 fotogramas. **No murió**: el intento terminó por falta de avance. No completó el nivel.
- **Evidencias:** `reproduccion_generalizacion_A_en_B.txt`, `trayectoria_generalizacion_A_en_B.csv` (cada 10 fotogramas: posición, estado y botones) y capturas `20261124_194832_reproduccion_generalizacion_A_en_B_{emulador,escritorio}.png`.
- **Comparación con el control:** durante los primeros 50 fotogramas la secuencia de botones y la posición son idénticas en A y en B. A partir del fotograma 60 divergen: en YI1, Mario sube por una pendiente saltando; en YI2, en terreno llano, mantiene «Abajo + B + Y + Derecha», se agacha, se detiene en X = 141 y repite la misma acción hasta agotar el tiempo.

### 5.6 Entrenamiento del escenario B

- Script: v2 (`[MOD-10]` y `[MOD-11]`), con el mismo núcleo NEAT que A.
- Configuración **idéntica** a la de A: mismos valores por defecto, misma semilla, mismos límites y criterio de parada, y el mismo único ajuste (`AUTO_SALIR = true`). Inicio: 24/11/2026, 19:49.
- **Incidente:** pantalla azul del sistema (0x1E, `C0000096`) a las 22:18, durante la generación 25.
  - `checkpoint.pool` (periódico, 22:16:50) y los respaldos por generación quedaron íntegros.
  - `estado_entrenamiento.txt` quedó corrupto (364 bytes nulos). Se conservó como `estado_entrenamiento_CORRUPTO_tras_pantallazo_2218.txt` y se **reconstruyó** desde `metricas_genomas.csv` y `eventos.log` con los valores del checkpoint (8868 s acumulados, 149 evaluaciones de la generación 25).
  - Las 42 evaluaciones posteriores al checkpoint se apartaron en `metricas_genomas_posteriores_al_checkpoint_pantallazo.csv`; la copia íntegra previa está en `metricas_genomas_ANTES_de_recuperacion.csv`.
  - Reanudación a las 22:26 con `[MOD-11]`. **Las 42 reevaluaciones coincidieron exactamente** (especie, genoma, fitness, distancia, fotogramas y nivel completado), lo que confirma que la recuperación no alteró el experimento.
  - Los ~1,4 min de cálculo perdidos no se suman al tiempo de entrenamiento. Al reanudar, el generador aleatorio arrancó de nuevo con la semilla (ver Fase 3).
- **Fin:** 22:57:42, por el criterio de 10 generaciones después de completar el nivel (primera vez en la generación 17), al cerrar la generación 27. Tiempo acumulado: 10 725 s (178,75 min).
- **Hardware:** GPU ≤ 57 °C; RAM del sistema ≤ 54,6 %; EmuHawk ≤ 2,3 GB; ningún límite del monitor activado.
- **Evidencias:** la captura de escritorio del récord de la generación 21 (`20261124_213723_record_gen21_fit4846_escritorio.png`) **no es válida**. El emulador no aparece en ninguno de los dos monitores, probablemente porque estaba minimizado, y además muestra contenido personal del usuario. **No debe incluirse en los entregables.** La imagen del emulador de ese momento muestra «Gen 21» con el sello, pero el marcador conserva el máximo anterior (4822). Las demás capturas clave de B (generación 1, fitness > 1000 en la 6, nivel completado en la 17 y la final) son válidas.

## Fases 6 y 7 — Reproducciones, vídeos, métricas y organización (25/11/2026)

- **`monitor_hardware.py`:** antes de capturar, restaura (`SW_RESTORE`) las ventanas de EmuHawk que estén minimizadas y espera 1,2 s.
- **`config.ini`:** `FFmpegFormat` pasó de `""` a `"AVI Lossless FFV1"`, para grabar vídeo desde la línea de comandos (`--dump-type=ffmpeg --dump-name=…`) sin que aparezca ningún cuadro de diálogo. `ejecutar_escenario.ps1` acepta el parámetro `-Video`.
- **Reproducción del mejor individuo** (modo reproducir, en tiempo real, con `[MOD-11]`), a partir de copias byte a byte de las poblaciones finales (`trabajo/reproducciones/`):
  - **A:** especie 33, genoma 1 → fitness **4641,5**, X = 4824, 2365 fotogramas, nivel completado. Idéntico al récord de la generación 35.
  - **B:** especie 23, genoma 1 → fitness **4846**, X = 4825, 1958 fotogramas, nivel completado. Idéntico al récord de la generación 21.
  - La captura de la reproducción de B sustituye, **como evidencia de la mejor generación de B**, a la captura de escritorio no válida del 24/11 a las 21:37. Junto a ella se entrega la imagen original del emulador de la generación 21 (`03b_…`).
- **Vídeos:** grabación sin pérdida (FFV1, 256×224, 60 fps; A 40,4 s, B 33,6 s). Se convirtieron a MP4 (H.264, escala 4× por vecino más próximo, sin audio porque el sonido está desactivado). Se añadió una franja superior de identificación (escenario, fitness, fecha y hora de grabación, usuario y tiempo transcurrido) con `drawtext` de FFmpeg. Esa franja es un **rótulo añadido después de la grabación**; las imágenes del juego no se modificaron.
- **Datos, tabla y gráficos:** `trabajo/generar_resultados.py` los genera exclusivamente desde los registros reales.
- **Organización:** `trabajo/organizar_entregables.py` copia los archivos a `entregables/` y verifica cada copia por SHA-1 (`MANIFIESTO_SHA1.txt`). Se excluyeron la captura de escritorio de la generación 21 de B (no muestra el emulador y contiene datos personales) y la captura final de A (el emulador v1 se cerró antes de la captura).

## Nomenclatura final (25/11/2026)

Los scripts se renombraron de `apellido1_apellido2_escenario{A,B}.lua` a **`forero_martin_escenario{A,B}.lua`** con los apellidos del estudiante (`APELLIDOS` en `construir_escenarios.py`). El contenido es idéntico byte a byte (mismo SHA-1); solo cambia el nombre del archivo. Las copias con el nombre provisional se conservan en `trabajo/escenario{A,B}/nombre_provisional/`. Las menciones a `apellido1_apellido2` en las secciones anteriores de este registro corresponden al nombre provisional usado durante los entrenamientos.

## Correcciones de la auditoría (25/11/2026)

No se repitió ningún entrenamiento ni se cambió ningún parámetro. Ningún resultado experimental se modificó.

1. **Evidencia de la mejor generación de B.**
   - **Archivo usado:** `trabajo/escenarioB/backup.20.escenarioB_YI2.State.pool`, que el script original sobrescribe con la población completa en el instante de cada nuevo máximo.
   - **Verificación de que corresponde al récord:**
     - fecha de escritura 24/11 21:37:23, igual a la del evento «nuevo fitness maximo: 4846» de `eventos.log`;
     - generación interna 20, que se muestra como «Gen 21»;
     - fitness máximo del archivo 4846;
     - único genoma con 4846: especie 34, genoma 10, el mismo de `metricas_genomas.csv`.
   - **Reproducción** a partir de una copia byte a byte (SHA-1 `6B483FF9…`): fitness 4846, X = 4825, 1958 fotogramas, nivel completado.
   - **Captura:** muestra «Gen 21 species 34 genome 10», «Max Fitness 4846» y a Mario cruzando la meta. Es ahora `evidencias/escenarioB/03_mejor_generacion_gen21_fit4846_escritorio.png`. La reproducción con la población final (que mostraba «Gen 28») pasó a `06_reproduccion_mejor_individuo_escritorio.png`.
2. **Comentarios en los scripts Lua.**
   - **Qué se añadió:** `construir_escenarios.py` inserta, mediante `comentarios_funciones.py`, un bloque de comentarios en español antes de cada una de las 50 funciones originales y antes de los bloques de parámetros, del bucle principal y del formulario. Codificación UTF-8: el original es ASCII puro, así que sus bytes no cambian.
   - **Copia intacta previa:** `trabajo/escenario{A,B}/sin_comentarios/` (SHA-1 `15f2966c…` y `ceec8c15…`), también en `codigo/historial/v2_sin_comentarios/`.
   - **Comparación:** en cada script, 0 líneas eliminadas o modificadas y 223 líneas añadidas, todas de comentario; la secuencia de diferencias contiene solo inserciones (`diff_comentarios_escenario{A,B}.txt`).
   - **Funcionalidad comprobada:**
     - B comentado: reprodujo el récord de la generación 21 (4846).
     - A comentado: reprodujo su mejor individuo (4641,5; X = 4824; 2365 fotogramas).
     - Ruta de entrenamiento de A comentado (población 300, misma semilla, 2 generaciones): resultados idénticos al entrenamiento real (generación 1: máximo 26 y promedio 2,92; generación 2: 26 y 3,8267; 300 y 240 especies).
3. **Gráfico de evolución de la población:** `graficos/evolucion_poblacion_A_vs_B.png` (número de especies y tasas medias de mutación de pesos, enlaces y neuronas por generación), generado por `generar_resultados.py` desde `metricas_generaciones.csv`.
4. **Figuras en el informe:** `INFORME_PUNTO3.md` incrusta 11 figuras numeradas consecutivamente con su pie (Figuras 1–6: capturas obligatorias; Figuras 7–10: gráficos; Figura 11: generalización).

**Verificaciones adicionales:**
- Los 7 valores de la tabla de métricas se recalcularon desde los registros crudos. El fitness promedio de la última generación se reconstruyó **de forma independiente**: fitness de las élites leído de la población guardada más los individuos evaluados en `metricas_genomas.csv`. Resultado: A = 1202,0417 (38 élites + 262 evaluados; separando por marca de tiempo los hijos que ya contenía `backup.34`, sobrescrito en el récord de las 19:21:31) y B = 1868,3367 (47 + 253). Ambos coinciden con la tabla.
- Al análisis se añadieron el criterio explícito de 50 generaciones **consecutivas** y la tabla de trayectorias que respalda los tres comportamientos fallidos.

## Privacidad de las capturas de escritorio (25/11/2026)

A petición del estudiante, las 13 capturas de escritorio entregadas se anonimizaron con `trabajo/anonimizar_capturas.py`, invocado por `organizar_entregables.py`.

- **Qué se conserva sin modificar:**
  - la franja superior (fecha, hora, usuario, equipo, escenario, generación y fitness máximo);
  - la ventana del juego (rectángulo completo);
  - la consola Lua y el formulario «Fitness», con su forma exacta, obtenida de sus fondos claros y depurada para no arrastrar texto de otras aplicaciones;
  - el reloj de la barra de tareas de Windows.
- **Qué se oculta:** todo lo demás (otras aplicaciones, fondo de pantalla e iconos), en gris. Se añadió una franja inferior que lo indica.
- **Regiones:** detectadas automáticamente y revisadas una por una (`regiones_capturas.json`). En las dos capturas con dos monitores (`escenarioB/04` y `05`) los bordes de las ventanas se midieron a mano, porque la detección había unido zonas claras del fondo de pantalla.
- **Originales:** sin anonimizar, quedan solo en `trabajo/…/capturas/` (no entregados). `MANIFIESTO_SHA1.txt` registra el SHA-1 de cada versión entregada y el de su original.
- Las capturas del emulador (`*_emulador.png`) y los vídeos no muestran contenido ajeno al juego y no se modificaron.
