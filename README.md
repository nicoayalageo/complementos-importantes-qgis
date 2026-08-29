# Complementos importantes QGIS

**Catálogo curado de 50 complementos de QGIS para geología e hidrogeología.**

Filtrados a mano desde los **3.877 complementos compatibles** con QGIS 3.44, consultando
directamente el repositorio oficial (`plugins.qgis.org/plugins/plugins.xml?qgis=3.44`).
Cada entrada trae descargas reales, versión y fecha de última actualización — porque en
QGIS el problema no es encontrar un complemento, sino saber cuál sigue vivo.

> 📊 **[Ver el catálogo completo →](https://nicoayalageo.github.io/complementos-importantes-qgis/)**
> Versión navegable con buscador, filtro por estado de mantención y enlaces a cada ficha oficial.

---

## Si instalas solo seis

Ordenados por cuánto cambian el día a día, no por popularidad.

| # | Complemento | Para qué |
|:--|:---|:---|
| 1 | **[Midvatten](https://plugins.qgis.org/plugins/midvatten/)** | Base de datos de pozos, niveles, estratigrafía y diagramas Piper dentro de QGIS |
| 2 | **[qgSurf](https://plugins.qgis.org/plugins/qgSurf/)** | Rumbo/manteo desde el DEM e intersección de planos geológicos con la topografía |
| 3 | **[Relief Visualization Toolbox](https://plugins.qgis.org/plugins/rvt-qgis/)** | Sky-view factor y apertura positiva: revelan lineamientos que un hillshade esconde |
| 4 | **[OpenTopography DEM Downloader](https://plugins.qgis.org/plugins/OpenTopography-DEM-Downloader/)** | SRTM, ALOS, Copernicus y NASADEM recortados al área de interés |
| 5 | **[Geoscience](https://plugins.qgis.org/plugins/geoscience/)** | Desurvey de sondajes, secciones y grillado |
| 6 | **[Data Plotly](https://plugins.qgis.org/plugins/DataPlotly/)** | Gráficos interactivos ligados a la selección del mapa |

---

## Estado de mantención

| Etiqueta | Significa |
|:--|:--|
| 🟢 **Activo** | Actualizado en los últimos 12 meses |
| 🟡 **Estable** | Entre 1 y 4 años sin cambios, normalmente porque ya está terminado |
| 🔴 **Sin actualizar** | Más de 4 años — puede fallar en QGIS 3.44, pruébalo antes de depender de él |

Datos verificados al **29 de agosto de 2026** contra QGIS **3.44.13**.

---

## 💧 Hidrogeología

El área peor cubierta por QGIS de fábrica. Midvatten es el ancla; el resto son piezas
específicas que conviene sumar según el trabajo.

| Complemento | Descripción | Descargas | Versión | Estado |
|:---|:---|---:|:--|:--|
| **[Midvatten](https://plugins.qgis.org/plugins/midvatten/)** | Base de datos hidrogeológica en SQLite: sondajes, niveles, estratigrafía, series de tiempo y **diagramas Piper** | 54.895 | 1.8.3 | 🟢 2026-02 |
| **[EZ Piezo](https://plugins.qgis.org/plugins/ez_piezo/)** | Mapas piezométricos por kriging ordinario directo desde un CSV de pozos | 465 | 1.4.2 | 🟢 2026-08 |
| **[Qgis-Tim](https://plugins.qgis.org/plugins/qgistim/)** | Flujo subterráneo multicapa por elementos analíticos (TimML / TTim), sin malla | 3.718 | 0.7.3 | 🟢 2026-06 |
| **[iMOD](https://plugins.qgis.org/plugins/imodqgis/)** | Visualización 4D de salidas MODFLOW: cortes, series de tiempo, mallas UGRID | 12.785 | 0.5.3 | 🟢 2025-10 |
| **[ClimaPlots](https://plugins.qgis.org/plugins/climaplots/)** | 40+ años de clima diario (NASA POWER / ERA5) con tests de Mann-Kendall y Pettitt | 6.835 | 9.5 | 🟢 2026-08 |
| **[GEAQUA Capture Zones](https://plugins.qgis.org/plugins/GEAQUA_Capture_Zones/)** | Zonas de captura y tiempo de tránsito para un pozo de bombeo *(experimental)* | 138 | 0.41 | 🟢 2026-07 |
| **[THYRSIS](https://plugins.qgis.org/plugins/thyrsis/)** | Flujo y transporte de contaminantes en zona saturada y no saturada | 5.980 | 2.3.0 | 🟡 2025-02 |
| **[PaPRIKa Toolbox](https://plugins.qgis.org/plugins/Paprika/)** | Vulnerabilidad de acuíferos kársticos (método PaPRIKa) | 4.816 | 2.2 | 🟡 2024-01 |
| **[QGeoloGIS](https://plugins.qgis.org/plugins/QGeoloGIS/)** | Visualización de *well logs* — usa OpenLog en su lugar si falla | 21.092 | 1.9.0 | 🔴 2021-06 |
| **[Groundwater Vulnerability](https://plugins.qgis.org/plugins/GroundwaterVulnerability/)** | Vulnerabilidad de acuíferos por el método GLA | 16.752 | 2.0 | 🔴 2019-06 |

## ⛰️ Geología estructural y mapeo

qgSurf y qProf juntos cubren casi todo el trabajo de actitudes, trazas y secciones.

| Complemento | Descripción | Descargas | Versión | Estado |
|:---|:---|---:|:--|:--|
| **[qgSurf](https://plugins.qgis.org/plugins/qgSurf/)** | Intersecta planos geológicos con el DEM y calcula **rumbo y manteo** desde puntos | 82.131 | 4.0.2 | 🟢 2026-01 |
| **[beePen](https://plugins.qgis.org/plugins/beePen/)** | Dibujo a mano alzada sobre el mapa — mapeo de campo y bosquejos rápidos | 51.301 | 0.2.6 | 🟢 2026-05 |
| **[Geology tools](https://plugins.qgis.org/plugins/Geology_tools/)** | Utilidades para geología, hidrogeología y microzonificación sísmica | 5.492 | 2.0.3 | 🟢 2026-04 |
| **[qProf](https://plugins.qgis.org/plugins/qProf/)** | Perfiles desde DEM/GPX con **proyección de actitudes estructurales y trazas** | 209.905 | 0.5.0 | 🟡 2022-11 |
| **[Line direction histogram](https://plugins.qgis.org/plugins/LineDirectionHistogram/)** | Diagramas de roseta de orientación de líneas | 55.399 | 3.2 | 🟡 2025-02 |
| **[NetworkGT](https://plugins.qgis.org/plugins/network_gt/)** | Geometría y topología de **redes de fracturas**, con estimación de permeabilidad | 23.357 | 1.0 | 🔴 2020-11 |
| **[Stereonet](https://plugins.qgis.org/plugins/qgis-stereonet/)** | Estereogramas desde la tabla de atributos | 19.491 | 0.3 | 🔴 2018-05 |

## 🪨 Sondajes, exploración y geofísica

Si tus datos vienen de perforación, esta sección ahorra licencias de software minero
para tareas de visualización e interpretación.

| Complemento | Descripción | Descargas | Versión | Estado |
|:---|:---|---:|:--|:--|
| **[OpenLog](https://plugins.qgis.org/plugins/openlog/)** | Sondajes en 3D, secciones transversales y vistas de log/striplog | 19.192 | 1.9.2 | 🟢 2026-08 |
| **[SGTool](https://plugins.qgis.org/plugins/sgtool/)** | Campos potenciales: filtros y derivadas para **magnetometría y gravimetría** | 11.734 | 0.3.6 | 🟢 2026-07 |
| **[Sec Interp](https://plugins.qgis.org/plugins/sec_interp/)** | Extrae datos a lo largo de secciones para interpretación geológica | 3.743 | 3.6.0 | 🟢 2026-05 |
| **[Geochemistry Plotting Tools](https://plugins.qgis.org/plugins/geochem_plots/)** | Diagramas geoquímicos ligados a capas *(muy temprano, v0.0.4)* | 1.856 | 0.0.4 | 🟢 2026-06 |
| **[Geoscience](https://plugins.qgis.org/plugins/geoscience/)** | **Desurvey** de sondajes, secciones, grillado y utilidades de exploración | 123.244 | 1.17 | 🟡 2025-04 |
| **[geoCore](https://plugins.qgis.org/plugins/geoCore/)** | Representación gráfica de columnas de sondaje y calicatas | 11.281 | 0.8.1 | 🔴 2021-08 |

## 🏔️ Terreno, DEM e hidrología superficial

| Complemento | Descripción | Descargas | Versión | Estado |
|:---|:---|---:|:--|:--|
| **[Whitebox Workflows](https://plugins.qgis.org/plugins/whitebox_workflows_for_qgis/)** | 700+ herramientas de terreno, hidrología, vectores y LiDAR | 52.076 | 2.1.3 | 🟢 2026-06 |
| **[SRTM-Downloader](https://plugins.qgis.org/plugins/SRTM-Downloader/)** | Tiles SRTM directo desde los servidores de NASA | 710.920 | 3.3.4 | 🟢 2026-07 |
| **[LAStools](https://plugins.qgis.org/plugins/LAStools/)** | Nubes de puntos LAS/LAZ *(requiere binarios externos, varios de pago)* | 551.186 | 2.4.0 | 🟢 2026-06 |
| **[OpenTopography DEM Downloader](https://plugins.qgis.org/plugins/OpenTopography-DEM-Downloader/)** | DEMs globales recortados a tu extensión | 474.698 | 4.2 | 🟢 2026-07 |
| **[Profile tool](https://plugins.qgis.org/plugins/profiletool/)** | Perfiles de terreno interactivos con exportación a CSV | 1.708.965 | 4.3.4 | 🟢 2026-03 |
| **[Crayfish](https://plugins.qgis.org/plugins/crayfish/)** | Capas de malla: contornos, animaciones y series de resultados hidrodinámicos | 204.749 | 4.0.0 | 🟢 2025-11 |
| **[ArcGeek Calculator](https://plugins.qgis.org/plugins/ArcGeekCalculator/)** | Coordenadas, cuencas, uso de suelo e inundación — documentado en español | 183.245 | 4.1.9 | 🟢 2026-07 |
| **[Relief Visualization Toolbox](https://plugins.qgis.org/plugins/rvt-qgis/)** | **Sky-view factor**, apertura positiva/negativa, sombreado multidireccional | 117.106 | 1.0.1 | 🟢 2026-07 |
| **[Terrain Shading](https://plugins.qgis.org/plugins/TerrainShading/)** | Sombreado de terreno incluida oclusión ambiental | 86.462 | 0.9.99 | 🟢 2026-05 |
| **[EasyDEM](https://plugins.qgis.org/plugins/qgis-EasyDEM-plugin/)** | DEMs vía Google Earth Engine, recortados al área | 34.876 | 9.5 | 🟢 2026-08 |
| **[PCRaster Tools](https://plugins.qgis.org/plugins/pcraster_tools/)** | Álgebra de mapas, direcciones de flujo y cuencas con el motor PCRaster | 101.317 | 0.4.0 | 🟡 2025-05 |

## 📐 Interpolación y geoestadística

QGIS trae IDW y TIN básicos. Para kriging con variograma de verdad necesitas uno de estos.

| Complemento | Descripción | Descargas | Versión | Estado |
|:---|:---|---:|:--|:--|
| **[Smart-Map](https://plugins.qgis.org/plugins/Smart_Map/)** | Kriging ordinario y Support Vector Machine, con zonas homogéneas | 165.989 | 1.5.1 | 🟢 2026-06 |
| **[Isoliner](https://plugins.qgis.org/plugins/grid_isolines/)** | Kriging 2D con motor **GSLIB KB2D** e isolíneas/polígonos de contorno | 4.404 | 5.9.1 | 🟢 2026-08 |

## 🛰️ Datos base y teledetección

| Complemento | Descripción | Descargas | Versión | Estado |
|:---|:---|---:|:--|:--|
| **[QuickMapServices](https://plugins.qgis.org/plugins/quick_map_services/)** | Mapas base e imágenes satelitales en un clic desde el catálogo QMS | 12.176.627 | 1.4.0 | 🟢 2026-08 |
| **[QuickOSM](https://plugins.qgis.org/plugins/QuickOSM/)** | Consultas a OpenStreetMap vía Overpass | 3.245.196 | 2.5.3 | 🟢 2026-06 |
| **[Google Earth Engine](https://plugins.qgis.org/plugins/ee_plugin/)** | Catálogo completo de GEE dentro de QGIS, procesado en la nube | 1.054.592 | 0.3.3 | 🟢 2026-08 |
| **[QQuake](https://plugins.qgis.org/plugins/qquake/)** | Catálogos sísmicos y estaciones desde servicios FDSN | 15.151 | 1.9 | 🟢 2026-05 |
| **[Semi-Automatic Classification](https://plugins.qgis.org/plugins/SemiAutomaticClassificationPlugin/)** | Descarga, preprocesa y clasifica imágenes satelitales | 2.641.379 | 8.5.0 | 🟡 2024-11 |

## 🔧 Utilidades del día a día

No son de geología, pero son las que más veces al día vas a usar.

| Complemento | Descripción | Descargas | Versión | Estado |
|:---|:---|---:|:--|:--|
| **[Lat Lon Tools](https://plugins.qgis.org/plugins/latlontools/)** | Capturar y hacer zoom a coordenadas en decimal, DMS, UTM, MGRS, WKT o Geohash | 1.834.138 | 3.7.6 | 🟢 2026-06 |
| **[Qgis2threejs](https://plugins.qgis.org/plugins/Qgis2threejs/)** | Visualización 3D del terreno con exportación web y a glTF | 1.483.080 | 2.10.2 | 🟢 2026-05 |
| **[Shape Tools](https://plugins.qgis.org/plugins/shapetools/)** | Formas geodésicas: círculos, elipses, líneas de rumbo, buffers sobre el elipsoide | 691.824 | 3.5.3 | 🟢 2026-03 |
| **[Data Plotly](https://plugins.qgis.org/plugins/DataPlotly/)** | Gráficos interactivos **ligados a la selección del mapa** | 438.060 | 4.5.1 | 🟢 2026-06 |
| **[Value Tool](https://plugins.qgis.org/plugins/valuetool/)** | Valores de todas las capas ráster bajo el cursor, en tabla o gráfico | 374.633 | 3.1.0 | 🟢 2025-09 |
| **[MapSwipe Tool](https://plugins.qgis.org/plugins/mapswipetool_plugin/)** | Cortina deslizante para comparar dos capas | 233.345 | 1.4 | 🟢 2025-12 |
| **[Memory Layer Saver](https://plugins.qgis.org/plugins/MemoryLayerSaver/)** | Hace persistentes las capas temporales al guardar el proyecto | 145.331 | 6.0.1 | 🟢 2026-03 |
| **[Serval](https://plugins.qgis.org/plugins/Serval/)** | Edición de píxeles ráster a mano: valores anómalos, NoData, parchar un DEM | 81.135 | 3.32.0 | 🟡 2023-10 |
| **[Freehand raster georeferencer](https://plugins.qgis.org/plugins/FreehandRasterGeoreferencer/)** | Georreferencia un ráster arrastrándolo — ideal para mapas geológicos escaneados | 683.678 | 0.8.3 | 🔴 2021-02 |

---

## Cómo instalarlos

`Complementos → Administrar e instalar complementos` → pestaña **Todos** → buscar por nombre.

Para los marcados como experimentales hay que activar antes
`Configuración → Mostrar complementos experimentales`.

## Notas

**Nada específico para Chile.** Revisados los 3.877 complementos: no existe ninguno para
SERNAGEOMIN, DGA ni IDE Chile. La vía práctica es cargar los servicios WMS/WFS oficiales a
mano en `Capas → Añadir capa WMS/WMTS`, o buscarlos dentro de QuickMapServices, que sí
indexa varios servicios sudamericanos.

**Sobre las descargas.** El número es acumulado histórico, no usuarios activos, así que
favorece a lo antiguo. Léelo junto a la fecha: 465 descargas en un complemento de 2026
puede ser mejor apuesta que 20.000 en uno abandonado en 2018.

## Fuente

Datos extraídos de `https://plugins.qgis.org/plugins/plugins.xml?qgis=3.44`
el 29 de agosto de 2026. Selección y comentarios propios.

## Licencia

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es) — usa y adapta citando la fuente.
Los complementos listados tienen cada uno su propia licencia.
