# 🌍 Análisis espacial de avistamientos de Vespa velutina en Île-de-France

*Proyecto académico | Práctica de estadística espacial | 2026*

![QGIS](https://img.shields.io/badge/QGIS-589632?style=for-the-badge)
![Estadística espacial](https://img.shields.io/badge/Estadística_espacial-426E8C?style=for-the-badge)
![Getis-Ord](https://img.shields.io/badge/Getis--Ord-387C69?style=for-the-badge)
![Moran local](https://img.shields.io/badge/Moran_local-235B96?style=for-the-badge)

## 📌 Descripción y objetivo

Análisis de los patrones espaciales de avistamientos de *Vespa velutina*, especie exótica invasora, en la región de Île-de-France (Francia).

El objetivo principal fue identificar agrupaciones espaciales de avistamientos y evaluar la autocorrelación espacial de los registros mediante herramientas de estadística espacial.

## 🗺️ Resultado cartográfico

![Análisis espacial de Vespa velutina](imagenes/Miniatura/vespa_velutina_img.png)

## 📍 Datos utilizados

- **Especie:** Vespa velutina.
- **Ámbito geográfico:** Île-de-France (Francia).
- **Unidad de análisis:** municipios.
- **Datos:** registros de avistamientos.
- **Cartografía base:** OpenStreetMap.
- **Software:** QGIS 3.44.8.

## ⚙️ Metodología

- Representación espacial de los avistamientos por municipio.
- Aplicación del estadístico Getis-Ord Gi* para identificar hotspots y coldspots.
- Cálculo del índice de Moran local para evaluar la autocorrelación espacial.
- Comparación e interpretación de los resultados obtenidos mediante ambos métodos.
- Elaboración de una lámina cartográfica comparativa.

## 📊 Resultados y conclusiones

Ambos métodos permitieron identificar una concentración significativa de avistamientos en el entorno metropolitano de París.

El análisis de Getis-Ord Gi* identificó un hotspot principal en esta zona, mientras que el índice de Moran local evidenció un patrón de autocorrelación espacial positiva.

Estos resultados muestran la utilidad de la estadística espacial para identificar patrones geográficos de avistamientos de especies exóticas invasoras.

**Limitaciones:** los registros de avistamientos pueden estar condicionados por el esfuerzo de observación y la densidad de población humana, por lo que no representan necesariamente la abundancia real de la especie.

---

[⬅️ Volver a proyectos](../proyectos)
