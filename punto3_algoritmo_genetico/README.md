# Punto 3: algoritmo genético (NEAT) en Super Mario World

Se entrenó el algoritmo NEAT del script proporcionado en clase (MarI/O) en el emulador BizHawk 2.3.1 para completar dos niveles de *Super Mario World*:

- **Escenario A:** nivel 1-1 (Yoshi's Island 1).
- **Escenario B:** nivel 1-2 (Yoshi's Island 2).

Ambos niveles se completaron: fitness máximo de 4641,5 en A y de 4846 en B.

## Contenido

| Carpeta | Contenido |
|---|---|
| `codigo/` | `forero_rodriguez_torres_escenarioA.lua` y `…B.lua` (script de clase con las modificaciones marcadas `[MOD-n]` y comentado función por función) y los estados iniciales de cada nivel (`.State`) |
| `modelos/` | Poblaciones finales entrenadas (`.pool`); cada una contiene el mejor individuo de su escenario |
| `analisis/` | `forero_rodriguez_torres_analisis_punto3.ipynb` y los registros de entrenamiento que lee (`datos/`) |
| `evidencias/` | Población guardada en el instante del récord del escenario B (generación 21), con la que se reprodujo la captura de la mejor generación |
| `REGISTRO_CAMBIOS.md` | Registro detallado de las modificaciones `[MOD-n]` del script, sus verificaciones y los incidentes del entrenamiento. Las rutas que menciona (`trabajo/`, `entregables/`) son las de la carpeta de trabajo original, y los scripts se llamaban `forero_martin_escenario{A,B}.lua` antes de renombrarlos con los apellidos del grupo |

## Requisitos

- Windows 10 u 11 con BizHawk 2.3.1.
- ROM *Super Mario World (USA, Europe)*. No se incluye en el repositorio.
- Para el notebook: Python 3 con `pandas` y `matplotlib`.

## Cómo ejecutarlo

**Entrenar un escenario**

1. Abrir la ROM en BizHawk.
2. Abrir la consola Lua (Tools → Lua Console).
3. Cargar el `.lua` del escenario desde la carpeta `codigo/`. El `.State` correspondiente debe estar en la misma carpeta.

**Reproducir el mejor individuo, sin evolución**

1. Copiar la población de `modelos/` a la carpeta `codigo/`.
2. En `codigo/`, crear un archivo `config_override.lua` con este contenido:

```lua
MODO = "reproducir"
POOL_REPRODUCIR = "forero_rodriguez_torres_poblacion_final_escenarioA.pool"
TURBO = false
```

3. Cargar el `.lua` del escenario.

**Prueba de generalización (mejor individuo de A en el nivel B)**

Se usa la misma configuración de reproducción, con la población de A, y se añade la línea `ESTADO_INICIAL = "escenarioB_YI2.State"`.

**Análisis**

Abrir el notebook desde la carpeta `analisis/` y ejecutar todas las celdas. Genera:

- la tabla de métricas;
- la tasa de mejora por generación;
- los tramos sin mejora;
- los gráficos de convergencia.

Los videos del mejor individuo de cada escenario están enlazados en el informe.
