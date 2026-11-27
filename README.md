# Tempo

Herramienta de apoyo a la decisión para la siembra de **postrera** en el Corredor Seco centroamericano, desarrollada originalmente durante un hackathon. A partir de coordenadas de una parcela y series climáticas históricas (2001–2025), compara tres estrategias de rotación mediante un balance hídrico diario simplificado y validación retrospectiva (*hindcast*).

> Tempo es una herramienta exploratoria de apoyo técnico; sus resultados deben contrastarse con criterio agronómico local antes de tomar decisiones en campo.

## Qué problema aborda

Tras una siembra de *primera* afectada por déficit hídrico o canícula prolongada, decidir qué sembrar en *postrera* implica equilibrar riesgo de sequía, exceso de lluvia al cierre del ciclo, demanda de agua, aporte nutricional y protección del suelo. Tempo simula año por año cómo habría respondido cada alternativa bajo las condiciones históricas de lluvia, temperatura y suelo del punto evaluado.

### Estrategias comparadas

| Clave | Estrategia | Composición | Balance principal |
|---|---|---|---|
| `A` | Frijol de relevo | Frijol de ciclo corto (`1.0`) | Práctica tradicional tras maíz; fija nitrógeno, pero es sensible a sequía en floración y lluvia excesiva en maduración. |
| `B` | Sorgo + frijol | Sorgo / maicillo (`0.6`) + frijol (`0.4`) | Mayor tolerancia a sequía y cobertura del suelo en pendientes; ciclo del sorgo más largo hacia la época seca. |
| `C` | Segundo maíz | Maíz (`1.0`) | Prioriza reserva de grano; presenta la mayor demanda hídrica y no aporta nitrógeno al suelo. |

## Arquitectura y flujo de datos

El proyecto se divide en cuatro etapas secuenciales:

1. **Captura y caché (`fetch.py`):** descarga series diarias de NASA POWER, propiedades del suelo (0–30 cm) de ISRIC SoilGrids v2 y, de forma opcional mediante Google Earth Engine, precipitación de GPM IMERG V07 y elevación/pendiente de SRTM GL1. Todo se guarda fuera del repositorio en `~/.cache/tempo` (configurable con `TEMPO_CACHE`).
2. **Indicadores diarios (`indicators.py`):** prioriza lluvia diaria de IMERG (día local UTC-6) y completa huecos con NASA POWER; aplica corrección térmica por gradiente altitudinal (`-0.0065 °C/m`) cuando se conoce la elevación de la parcela y de la celda; calcula la evapotranspiración de referencia (`ET0`) con Hargreaves (FAO-56 eq. 52) usando `(Tmax + Tmin) / 2`.
3. **Simulación retrospectiva (`hindcast.py`):** corre un balance hídrico diario por cultivo (estilo FEWS NET WRSI) a partir del inicio detectado de la postrera para cada año completo y clasifica el desempeño (`good` >= 80, `partial` 60–80, `failure` < 60, degradando una clase si hay estrés hídrico durante la floración).
4. **Motor de decisión y salida (`engine.py`, `build_page.py`):** evalúa los años análogos en modo *leave-one-out* según la clase de canícula, combina el puntaje climático (`0.6`) con atributos agronómicos (`0.4`, multiplicando por `1.5` el peso de protección de suelo si la pendiente supera el 15%) y genera `out/<zona>.json`. `build_page.py` incrusta esos JSON en `web/template.html` para producir una página estática autocontenida en `web/index.html`.

## Fuentes de datos

| Fuente | Variables utilizadas | Resolución / método |
|---|---|---|
| GPM IMERG V07 (Google Earth Engine) | Precipitación diaria acumulada en día local (UTC-6) | Reducción puntual en servidor (~10 km) |
| NASA POWER Daily AG | `T2M`, `T2M_MAX`, `T2M_MIN`, `RH2M`, radiación solar, lluvia de respaldo | API puntual (~55 km) |
| SRTM GL1 (Google Earth Engine) | Elevación y pendiente de la parcela | Reducción puntual en servidor (30 m) |
| ISRIC SoilGrids v2 | Arcilla, arena, limo y carbono orgánico (0–30 cm) | API puntual (250 m) |

Fuera del alcance del modelo: no se utilizan GLDAS, GAEZ, SMAP, ERA5, Sentinel-2, Landsat, ECOSTRESS ni GEDI.

## Requisitos e instalación

Requiere Python 3.10+ y un entorno virtual:

```bash
python -m venv ~/.venvs/tempo
~/.venvs/tempo/bin/pip install -r requirements.txt
```

Si vas a usar GPM IMERG y SRTM mediante Google Earth Engine, define tu proyecto por variable de entorno (opcional si ejecutas con `--no-gee`):

```bash
export TEMPO_GEE_PROJECT=<tu-proyecto-gee>
```

## Uso

```bash
# 1. Descargar datos para las zonas definidas en config.py
~/.venvs/tempo/bin/python fetch.py
# Alternativa sin Google Earth Engine (solo NASA POWER + SoilGrids):
# ~/.venvs/tempo/bin/python fetch.py --no-gee
# Coordenadas personalizadas:
# ~/.venvs/tempo/bin/python fetch.py --lat 13.7964 --lon -89.8010 --key parcela

# 2. Ejecutar análisis, validación y generar out/<zona>.json
~/.venvs/tempo/bin/python engine.py

# 3. Generar la vista estática en web/index.html
~/.venvs/tempo/bin/python build_page.py

# 4. Ejecutar pruebas
~/.venvs/tempo/bin/python -m pytest tests -q
```

## Estructura del repositorio

```text
.
├── config.py              # Zonas, rango de fechas, rutas de caché y años de sequía documentados
├── crops.json             # Parámetros de cultivos (FAO-56), estrategias y WHC por textura
├── fetch.py               # Descarga de NASA POWER, SoilGrids y GEE (IMERG / SRTM)
├── indicators.py          # Precipitación combinada, corrección térmica por elevación y ET0
├── hindcast.py            # Balance hídrico diario tipo WRSI y simulación histórica
├── engine.py              # Validación leave-one-out, puntuación multicriterio y exporte JSON
├── build_page.py          # Empaquetado estático de out/*.json en web/index.html
├── hindcast.md            # Resultados año por año (2001–2025) para Morazán y Choluteca
├── requirements.txt       # Dependencias de Python
├── tests/
│   ├── test_indicators.py # Pruebas unitarias de Hargreaves ET0 y corrección por elevación
│   ├── test_rules.py      # Reglas de integridad del repo (fuentes, secretos y JSON en git)
│   └── test_checks.py     # Verificaciones sobre out/parcela.json (sequías, señal, hindcast)
└── web/
    ├── template.html      # Plantilla de la interfaz web estática
    └── index.html         # Salida generada
```

## Supuestos y límites conocidos

- **Resultados del hindcast:** el detalle año por año (2001–2025, *leave-one-out*) está documentado en [hindcast.md](hindcast.md). En las pruebas actuales, la estrategia `C` domina prácticamente toda la serie (24 de 25 años en Morazán y 25 de 25 en Choluteca), por lo que igualar "misma estrategia siempre" empata o supera al selector; cuando las estrategias no se separan, la salida debe leerse como contexto climático de la temporada y no como recomendación fuerte.
- **Señal de canícula:** la correlación observada entre duración de la canícula y lluvia acumulada septiembre–noviembre es débil (Spearman `0.04` en Morazán y `-0.18` en Choluteca).
- **Balance hídrico simplificado:** utiliza una zona radicular fija y fracción de agotamiento uniforme (`p = 0.5`, WRSI simplificado), no una implementación completa de FAO-56 con `Zr` dinámica, `p` específica por cultivo ni factor de respuesta `Ky`.
- **Parámetros sin calibración local:** los umbrales y coeficientes en `crops.json` (como el límite de `150 mm` de lluvia tardía para frijol, las proporciones `0.6 / 0.4` en cultivo asociado y la capacidad de agua disponible `WHC` de `130 mm` para suelo arcilloso) son valores de partida pendientes de validación agronómica en campo (por ejemplo con CENTA).
- **Resolución espacial y elevación:** la precipitación satelital representa celdas (~10 km en IMERG, ~55 km en POWER) y no mediciones de pluviómetro en parcela; si falta la elevación de la parcela o de la celda, no se aplica corrección térmica (`temp_correction_c = null`) y se emite una advertencia.
- **Sin datos de cosecha ni circularidad:** no existen registros locales de rendimiento para calibrar en quintales; la validación de sequías (`VALIDATION_DROUGHT_YEARS`) excluye explícitamente el año objetivo (`TARGET_YEAR = 2026`).

## Desarrollo asistido por IA

En el desarrollo de este proyecto se utilizaron herramientas de IA como apoyo técnico en distintas etapas:

- **Claude:** implementación inicial del pipeline en Python (`fetch.py`, `indicators.py`, `hindcast.py`, `engine.py`) y pruebas base.
- **Devin:** revisión de integridad, separación de reglas de validación y ajustes en las pruebas y el modelo de *hindcast*.
- **AGY (Antigravity):** auditoría técnica de fórmulas (Hargreaves FAO-56, *leave-one-out*, circularidad y manejo de elevación faltante), rediseño de la vista estática y curación de la documentación.

Todo el código y los cambios resultantes se validaron contra la suite de pruebas (`pytest`) y las fuentes de datos documentadas.
