# El Otro Veracruz — Turismo Inteligente y Sustentable

**Problema Prototípico | Licenciatura en Ciencias de Datos para Negocios**  
Universidad Nacional Rosario Castellanos (UNRC) · Quinto Semestre · Grupo 502 · Periodo 2026-2

🌐 **Prototipo web en vivo:** [https://esmeborce.github.io/el-otro-veracruz/](https://esmeborce.github.io/el-otro-veracruz/)

---

## Descripción del proyecto

**«El Otro Veracruz»** es una estrategia publicitaria piloto basada en Ciencia de Datos, con un presupuesto acotado de **MXN $30,000**, diseñada para redistribuir flujos turísticos en el estado de Veracruz hacia **seis municipios alternativos con capacidad disponible** (**Actopan, Atlahuilco, Fortín, Hueyapan de Ocampo, Tamiahua y Xico**), evitando trasladar la saturación a comunidades con infraestructura limitada.

El proyecto articula de manera secuencial las seis Unidades de Aprendizaje del semestre sobre fuentes oficiales verificables (**DataTur**, **INEGI DENUE** y **SECTUR Veracruz**) complementadas con flujos recientes de clima (**Open-Meteo**) y prensa digital (**Google News RSS**).

---

## Integrantes del equipo

* Denise Esmeralda Castañeda Borceguí
* Juan Manuel Machuca Gámez
* Ilia Kurmanov

---

## Integración de las seis Unidades de Aprendizaje

| Unidad de Aprendizaje | Archivo principal | Aporte al proyecto |
| :--- | :--- | :--- |
| **Almacenamiento de Grandes Volúmenes** | `notebooks/pp_herramientas.ipynb` | Arquitectura Lambda (Data Lake en formato Parquet, Spark SQL y micro-batch con Spark Structured Streaming). Consolida 7 tablas curadas y alertas climáticas. |
| **Minería de Datos** | `notebooks/pp_mineria.ipynb` | 41 reglas exploratorias con Apriori (Ruta del Café, Lift = 12.2; Ruta Aventura, Lift = 8.7), sentimiento controlado en prensa (consulta neutra + test de Fisher, p = 1.0000) y 4 comunidades en grafos (NetworkX, Q = 0.266). |
| **Aprendizaje de Máquina** | `notebooks/pp_ML.ipynb` | Clasificación de temporada alta (Árbol de Entropía podado, Recall = 0.872, F1 = 0.819), intensidad estacional (Árbol de Regresión, R² = 0.546) y detección de 15 municipios emergentes para la Fase 2. |
| **Investigación de Operaciones** | `notebooks/pp_IO.ipynb` | Etapa 1: selección óptima anti-saturación de 6 municipios vía MILP/HiGHS (37/62 actividades cubiertas). Etapa 2: reparto de MXN $30,000 vía Simplex Dual, análisis de dualidad y sensibilidad. |
| **Modelos Estocásticos** | `notebooks/pp_estocasticos.ipynb` | Cadena de Markov (82 transiciones consecutivas), Bootstrap por bloques, simulación de Monte Carlo (100,000 réplicas), análisis de Tornado y Proceso de Poisson con regla semanal de monitoreo y pausa. |
| **Mercadotecnia Digital** | `index.html`, `proveedores.html`, `viajes.html` | Identidad visual *Tinta y Tierra*, Buyer Persona (*Alex*), micrositio funcional en GitHub Pages, 3 formularios de validación primaria (LFPDPPP), atribución UTM y tablero de KPIs. |

---

## Resultados clave del piloto (MXN $30,000)

* **Cartera seleccionada (Etapa 1 MILP):** Actopan, Atlahuilco, Fortín, Hueyapan de Ocampo, Tamiahua y Xico (excluyendo 13 destinos saturados).
* **Reparto por temporada (Etapa 2 Simplex Dual):** 75% Temporada Alta / Desvío (`$22,500`) y 25% Temporada Valle (`$7,500`).
* **Reparto por canal digital:** 45% Redes Sociales y Video (`$13,500`), 35% Búsqueda (`$10,500`) y 20% Contenido Web (`$6,000`).
* **Proyección simulada (Monte Carlo, 100,000 réplicas):** ~540 visitantes adicionales esperados (media `539.8`, IC 90% `[373.3, 723.3]`), costo de referencia `$55.60 MXN` por visitante y derrama bruta referencial de `~$809,700 MXN` (ticket orientativo `$1,500 MXN`).
* **Control de saturación:** Riesgo conjunto acotado a `9.65%` (frente a `99.62%` si se concentrara en Atlahuilco o `16.30%` en Tamiahua), con protocolo semanal de pausa ante alertas de capacidad (`P90`) o clima adverso (lluvia > 1.0 mm o viento > 30 km/h).

---

## Estructura del repositorio

```text
el-otro-veracruz/
├── README.md                                        # Documentación principal del proyecto
├── index.html                                       # Micrositio principal (GitHub Pages)
├── proveedores.html                                 # Directorio y registro de prestadores locales
├── viajes.html                                      # Comunidad y experiencias compartidas
├── notebooks/                                       # Cuadernos ejecutables en Google Colab
│   ├── pp_herramientas.ipynb                        # Arquitectura Lambda, Parquet, Spark SQL y Streaming
│   ├── pp_mineria.ipynb                             # Apriori, TF-IDF, Fisher y grafos NetworkX
│   ├── pp_ML.ipynb                                  # Regresión logística, árboles podados y calendario
│   ├── pp_estocasticos.ipynb                        # Markov, Bootstrap, Monte Carlo, Tornado y Poisson
│   └── pp_IO.ipynb                                  # MILP anti-saturación, Simplex Dual y dualidad
├── data/
│   ├── raw/                                         # Fuentes oficiales originales (Zona Raw)
│   │   ├── datatur_veracruz_monthly.csv
│   │   ├── mart_infraestructura_municipio_veracruz.csv
│   │   └── veracruz_pp3_master_with_originals.sqlite
│   └── parquet/                                     # Data Lake en formato Parquet (Zona Curated)
│       ├── datatur_ocupacion.parquet
│       ├── denue_infraestructura.parquet
│       ├── sectur_relaciones_actividades.parquet
│       ├── mart_integrado_veracruz.parquet
│       ├── streaming_clima_vivo.parquet
│       ├── streaming_noticias_veracruz.parquet
│       └── streaming_noticias_ml_subpromocionados.parquet
└── resultado/                                       # Tablas CSV exportadas por los notebooks
    ├── est_01_matriz_markov.csv
    ├── est_02_montecarlo_io.csv
    ├── est_04_tornado_sensibilidad.csv
    ├── io_anexo_216_relaciones_con_fuentes.csv
    ├── io_anexo_matriz_incidencia_61x78.csv
    ├── io_etapa1_sensibilidad_milp.csv
    ├── io_etapa2_asignacion_optima_lp.csv
    ├── io_etapa2_precios_sombra_dualidad.csv
    ├── io_etapa2_sensibilidad_lp.csv
    ├── min_02_validacion_ml_atractivos.csv
    ├── min_03_sentimiento_noticias.csv
    └── min_04_comunidades_grafo.csv
```

---

## Reproducibilidad

Los cuadernos están diseñados para ejecutarse en **Google Colab** (Python 3) con los archivos contenidos en `data/raw/` y `data/parquet/`:

1. Ejecutar `notebooks/pp_herramientas.ipynb` para generar o verificar las 7 tablas Parquet en `data/parquet/`.
2. Ejecutar `notebooks/pp_ML.ipynb` para construir el calendario estacional y la cartera de 15 municipios emergentes.
3. Ejecutar `notebooks/pp_IO.ipynb` para obtener la selección anti-saturación (HiGHS), el reparto Simplex Dual y los CSV de respaldo (`io_anexo_216_relaciones_con_fuentes.csv` e `io_anexo_matriz_incidencia_61x78.csv`).
4. Ejecutar `notebooks/pp_mineria.ipynb` y `notebooks/pp_estocasticos.ipynb` consumiendo directamente el Data Lake en Parquet.

---

## Identidad visual (*Tinta y Tierra*)

| Color | Código HEX | Uso principal |
| :--- | :---: | :--- |
| Tinta golfo | `#17505A` | Títulos, estructura y navegación |
| Salvia | `#8AA78F` | Fondos suaves y acentos naturales |
| Salvia profunda | `#5E8068` | Etiquetas de turismo sustentable y cafetales |
| Mostaza | `#D4A03D` | Llamados a la acción y énfasis |
| Ladrillo | `#B0472D` | Botones secundarios y alertas de capacidad |
| Ciruela | `#8E2F5B` | Acento cultural, artesanal y gastronómico |
| Hueso | `#FAF6EF` | Fondo editorial limpio |

---

## Fuentes oficiales

* **SECTUR — DataTur (2026):** Serie mensual de ocupación hotelera en Veracruz (2016–2024).
* **INEGI — DENUE y PIB Municipal (2026):** Inventario de unidades económicas para los 212 municipios de Veracruz.
* **SECTUR Veracruz (2025–2026):** Catálogo estatal de experiencias y actividades turísticas (61 municipios, 78 actividades, 216 relaciones).
* **Open-Meteo API & Google News RSS:** Flujos externos recientes de clima y prensa digital.

---

*Proyecto académico desarrollado en la Licenciatura en Ciencias de Datos para Negocios (UNRC, 2026-2). Las métricas de campaña y tableros corresponden a simulaciones del escenario moderado con fines de planeación piloto.*