# Solar Radiation Data Analysis & Spatial Mapping (Excel & ArcGIS)

Flujo completo de análisis de datos meteorológicos y cartografía temática: depuración e interpolación de **10 años de registros (2014–2024)** de **11 estaciones** en **Microsoft Excel**, validación con fuentes satelitales (**NASA, METEONORM, NREL**) y modelado espacial mensual de radiación solar en **ArcGIS** para las parroquias **San Juan** y **Quimiag** (Chimborazo, Ecuador).

*(End-to-end meteorological data analysis and thematic mapping workflow: cleaning and interpolation of **10 years of records (2014–2024)** across **11 stations** in **Microsoft Excel**, validation with satellite datasets (**NASA, METEONORM, NREL**), and monthly spatial solar radiation modeling in **ArcGIS** for **San Juan** and **Quimiag**, Chimborazo, Ecuador).*

---

## Metodología / Methodology

1. **Depuración e Interpolación en Excel (2014–2024):** Procesamiento de 10 años de series históricas, aplicando métodos de interpolación numérica para completar datos faltantes.
2. **Análisis Estadístico y Tablas Dinámicas:** Construcción de tablas dinámicas con segmentadores temporales (*Slicers*) para calcular métricas clave (`MÁX`, `PROM`, `MÍN`, `TOTAL`) de temperatura, humedad, presión, radiación solar y viento.
3. **Integración Satelital y Cartografía Mensual en ArcGIS:** Validación cruzada con repositorios internacionales (**NASA**, **METEONORM**, **NREL**) y generación de mapas mensuales (ciclo anual) de radiación solar en coordenadas UTM proyectadas, incorporando topografía (altitud) y vías de acceso.

---

## Resultados en Excel / Excel Pivot Tables & Statistical Summaries

### Parroquia San Juan (2014–2024)
![Tablas Dinámicas San Juan](tabla_dinamica_san_juan.jpeg)

### Parroquia Quimiag (2014–2024)
![Tablas Dinámicas Quimiag](tabla_dinamica_quimiag.jpeg)

---

## Resultados Cartográficos / Spatial Mapping Output (ArcGIS — Diciembre)

![Mapas de Radiación Solar - Diciembre (San Juan y Quimiag)](mapas_radiacion_san_juan_quimiag.jpeg)

---

## Herramientas / Tech Stack
* **Microsoft Excel** (Pivot Tables, Slicers, Numerical Interpolation, Statistical Metrics)
* **ArcGIS** (Spatial Analyst, Spatial Interpolation, Thematic Cartography)
* **PVsyst** | **NASA / NREL / METEONORM**
