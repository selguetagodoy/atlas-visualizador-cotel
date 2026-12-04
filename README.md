# Atlas de la Desconexión Digital de Chile 2026 — Visualizador público

[![Visualizer QA](https://github.com/selguetagodoy/atlas-visualizador-cotel/actions/workflows/site-qa.yml/badge.svg)](https://github.com/selguetagodoy/atlas-visualizador-cotel/actions/workflows/site-qa.yml)

Visualizador comunal asociado al **Atlas de la Desconexión Digital de Chile 2026**, investigación desarrollada por **Sebastián Elgueta Godoy** y difundida públicamente por COTEL.

**Proyecto canónico:** https://selguetagodoy.github.io/atlas-desconexion-digital-chile.html  
**Visualizador:** https://atlas-visualizador-cotel.vercel.app/  
**Repositorio de investigación:** https://github.com/selguetagodoy/atlas-desconexion-digital-chile.  
**Version DOI:** https://doi.org/10.5281/zenodo.22921209  
**Concept DOI:** https://doi.org/10.5281/zenodo.22921208

> COTEL participa como espacio de presentación y difusión sectorial. La autoría de la investigación, del Atlas y de la base asociada corresponde a Sebastián Elgueta Godoy.

## Qué incluye

- mapa comunal de Chile con indicadores seleccionables;
- buscador por comuna;
- ranking por indicador y región;
- ficha comunal con hogares sin Internet, dependencia móvil, Internet fijo, computador e IVD;
- dispersión entre hogares sin Internet y vulnerabilidad digital;
- síntesis metodológica para consulta pública;
- acceso al documento del Atlas disponible en el visualizador.

## Datos y generación

El script `scripts/build-data.ps1` genera los artefactos públicos utilizados por la aplicación:

- `public/data/atlas.json`
- `public/data/comunas.geojson`

Los insumos analíticos originales y las capas fuente se gestionan fuera de este repositorio de interfaz. Este repositorio **no reemplaza** el repositorio canónico de investigación ni constituye una publicación independiente de la base completa.

**Cómo interpretar el repositorio:**

- El **Atlas** es el proyecto de investigación y la referencia metodológica y citable.
- El **visualizador** es la interfaz pública para explorar indicadores seleccionados; su código y artefactos de publicación no equivalen a la base analítica íntegra.
- Los mapas y rankings deben leerse con las definiciones y restricciones metodológicas publicadas en la [ficha canónica](https://selguetagodoy.github.io/atlas-desconexion-digital-chile.html).

## Trazabilidad

Para metodología, fuentes, citación y límites de publicación, consultar:

- [Atlas — ficha canónica](https://selguetagodoy.github.io/atlas-desconexion-digital-chile.html)
- [Repositorio de investigación](https://github.com/selguetagodoy/atlas-desconexion-digital-chile.)
- [Source of Truth](https://github.com/selguetagodoy/atlas-desconexion-digital-chile./blob/main/SOURCE_OF_TRUTH.md)
- [Version DOI](https://doi.org/10.5281/zenodo.22921209)
- [Índice de Vulnerabilidad Digital](https://selguetagodoy.github.io/indice-vulnerabilidad-digital-chile.html)

## Desarrollo local

Es una aplicación estática. No requiere npm ni un build step para servir la interfaz.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build-data.ps1
```

## Despliegue

El proyecto está preparado para despliegue estático en Vercel. `robots.txt` y `sitemap.xml` apuntan a la URL pública del visualizador.

## Contexto sectorial SUBTEL — septiembre 2026

[Estadísticas administrativas actualizadas en Chile Digital Inclusion](https://github.com/selguetagodoy/Chile-Digital-Inclusion/blob/main/data/subtel_sector_2026/sector_snapshot_2026q3.csv). Se mantienen separados del mapa y del índice del Atlas, basados en el corte original de la investigación.


## Actualización complementaria Q3 2026 · 3 de diciembre de 2026

Ookla julio–septiembre de 2026: descarga fija 422,733 Mbps (637.455 tests), móvil 90,920 Mbps (137.207 tests); variación Q2–Q3 +0,396% y −4,625%. Promedios de tiles ponderados por tests, no medianas del índice global ni cobertura de hogares.

- [Nueve bases Q3: agregados, rankings, comparaciones y serie longitudinal](https://github.com/selguetagodoy/Ookla/tree/main/data/q3-2026)
- [Tiles canónicos y datos territoriales](https://github.com/selguetagodoy/Chile-Digital-Inclusion/tree/main/data/ookla)
- [Series SUBTEL septiembre 2026](https://github.com/selguetagodoy/Chile-Digital-Inclusion/tree/main/data/subtel_sector_series)

Fuente: [Speedtest® by Ookla® Global Fixed and Mobile Network Performance Maps](https://github.com/teamookla/ookla-open-data), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/); análisis de Sebastián Elgueta Godoy. Datos complementarios; no modifican el universo ni el snapshot citable del estudio original.
