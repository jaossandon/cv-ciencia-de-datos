# Jorge Ernesto Álvarez Ossandón

**Data Scientist | Geofísico | Estadística y machine learning**

ossandonjorge81@gmail.com · Chile

## Perfil

Cientista de datos y geofísico con más de 10 años de experiencia en análisis de datos y modelación estadística y científica. Desarrollo el ciclo completo de un proyecto de datos: extracción y validación de fuentes, diseño de bases de datos SQL, análisis exploratorio, modelos descriptivos y predictivos en Python y R, y visualización de resultados.

Mi experiencia combina investigación geofísica (radar antártico, hidroacústica, glaciología y modelación atmosférica), consultoría freelance para banca, retail y consultoría, y docencia de Física y Matemática desde 2017. Esta última trayectoria me permite documentar y presentar resultados técnicos de forma clara a equipos y áreas no técnicas.

## Competencias y evidencia

| Competencia | Qué demuestra | Dónde verlo |
|---|---|---|
| Bases de datos y SQL | Modelo relacional en SQLite con tablas de dimensiones y de hechos, vistas reutilizables y consultas con CTE, JOIN y funciones de ventana (`LAG`, `RANK`) | [Esquema](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/sql/schema.sql) · [Vistas](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/sql/vistas.sql) · [Consultas](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/tree/main/sql/consultas) · [Notebook](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/notebooks/02_base_de_datos_y_consultas_sql.ipynb) |
| Extracción, limpieza y validación de datos | Doce anuarios en Excel convertidos a formato largo, con el 99,78 % de los bloques cuadrando con los totales publicados; bitácora de trazabilidad de cada registro descartado | [Accidentabilidad](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/notebooks/01_extraccion_y_validacion.ipynb) · [Ventas retail](https://github.com/jaossandon/limpieza-ventas-retail-databricks/blob/main/notebooks/limpieza_ventas_retail.ipynb) |
| Análisis exploratorio de datos | Preguntas de negocio respondidas con indicadores de frecuencia, gravedad y mortalidad por sector, región, sexo, tamaño de empresa y mutualidad | [Resultados clave](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql#resultados-clave) |
| Estadística inferencial y computacional | Intervalos de confianza, prueba de Welch, tamaños de efecto, bootstrap, pruebas de permutación, jackknife y simulación Monte Carlo de potencia | [Inferencia](https://github.com/jaossandon/atraso-titulacion-universitaria-chile/blob/main/notebooks/01_exploracion_e_inferencia.ipynb) · [Remuestreo y simulación](https://github.com/jaossandon/atraso-titulacion-universitaria-chile/blob/main/notebooks/02_validacion_computacional.ipynb) |
| Modelos predictivos | Regresión logística con selección por AIC y BIC, odds ratios con bootstrap por conglomerado, curva ROC y umbral de Youden | [Notebook](https://github.com/jaossandon/atraso-titulacion-universitaria-chile/blob/main/notebooks/04_regresion_logistica.ipynb) |
| Datos faltantes | Diagnóstico del mecanismo de pérdida, imputación por regresión e imputación múltiple con reglas de Rubin | [Imputación](https://github.com/jaossandon/atraso-titulacion-universitaria-chile/blob/main/notebooks/03_preparacion_e_imputacion.ipynb) · [Impacto en el modelo](https://github.com/jaossandon/atraso-titulacion-universitaria-chile/blob/main/notebooks/05_impacto_de_la_imputacion.ipynb) |
| Big data con Apache Spark | RDDs, DataFrames con esquemas explícitos, joins optimizados con `broadcast` y Spark SQL validado contra la API de DataFrames | [Juegos Olímpicos](https://github.com/jaossandon/juegos-olimpicos-apache-spark/blob/main/notebooks/juegos_olimpicos_spark.ipynb) · [Databricks](https://github.com/jaossandon/limpieza-ventas-retail-databricks) |
| Integración de fuentes heterogéneas | API REST, MongoDB Atlas y MySQL integrados en un único DataFrame de Spark, con validación de conteos tras cada join | [Notebook](https://github.com/jaossandon/integracion-clima-aire-iot-spark/blob/main/integracion_clima_aire_iot.ipynb) |
| Visualización con Seaborn | Estilo gráfico unificado y funciones de gráficos reutilizables | [Notebook](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/notebooks/03_visualizacion_y_mapas.ipynb) · [Código](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/src/graficos.py) |
| Análisis geoespacial con GeoPandas | Unión de indicadores regionales con la cartografía oficial y mapas coropléticos | [Mapas](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/figuras/03_mapas_regionales.png) · [Código](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/src/mapas.py) |
| Documentación y comunicación de resultados | Cada proyecto con problema, datos, metodología, resultados con cifras, limitaciones e instrucciones de reproducción | [Accidentabilidad](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql#readme) · [Atraso en la titulación](https://github.com/jaossandon/atraso-titulacion-universitaria-chile#readme) |

## Proyectos

### Accidentabilidad laboral en Chile: base de datos SQL y análisis exploratorio (2014–2025)

[Ver repositorio](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql)

- **Pregunta:** dónde se concentran la frecuencia y la gravedad de los accidentes laborales en Chile, y cómo se compara la ACHS con las demás mutualidades.
- **Datos:** anuarios estadísticos de la Superintendencia de Seguridad Social (SUSESO), 2014 a 2025, y cartografía regional oficial de la Biblioteca del Congreso Nacional.
- **Métodos:** extracción y validación de cuadros en Python, base de datos SQLite con vistas y funciones de ventana, análisis exploratorio con Seaborn y mapas coropléticos con GeoPandas.
- **Resultado principal:** la tasa de accidentabilidad de las mutualidades bajó de 4,99 % en 2014 a 3,37 % en 2025, y frecuencia y gravedad no coinciden: minería tiene la menor tasa de accidentes, pero accidentes largos y mortales.

[Ver figura: Mapas regionales de accidentabilidad](https://raw.githubusercontent.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/main/figuras/03_mapas_regionales.png)

### Atraso en la titulación universitaria en Chile

[Ver repositorio](https://github.com/jaossandon/atraso-titulacion-universitaria-chile)

- **Pregunta:** cuánto se aparta la duración real de las carreras universitarias de su duración formal, qué factores explican ese atraso y con qué precisión se puede anticipar un atraso alto.
- **Datos:** registro oficial de Titulados en Educación Superior 2025 del Mineduc, con 105.063 titulados de pregrado universitario.
- **Métodos:** inferencia clásica, bootstrap, permutación, jackknife por institución, simulación Monte Carlo, imputación múltiple y regresión logística.
- **Resultado principal:** el titulado típico egresa con 2 semestres de atraso; el modelo logístico alcanza un AUC de 0,662, y la imputación múltiple reduce la discrepancia media de los odds ratios de 18,5 % a 7,3 % frente a la imputación por regresión.

[Ver figura: Brecha de atraso por sexo dentro de cada área de conocimiento](https://raw.githubusercontent.com/jaossandon/atraso-titulacion-universitaria-chile/main/figuras/fig_brecha_por_area.png)

### Procesamiento de datos con Apache Spark

| Proyecto | Qué resuelve | Resultado |
|---|---|---|
| [Juegos Olímpicos con Apache Spark](https://github.com/jaossandon/juegos-olimpicos-apache-spark) | Integración de seis archivos con formatos y problemas de calidad distintos, usando RDDs, DataFrames y Spark SQL | 271.116 participaciones integradas desde cinco tablas, sin pérdida ni duplicación de registros |
| [Integración de clima, calidad del aire y sensores IoT](https://github.com/jaossandon/integracion-clima-aire-iot-spark) | Integración de dos API REST, una base documental en MongoDB Atlas y una base MySQL de sensores ESP32 | 100 de 100 lecturas emparejadas tras corregir un desfase horario constante entre las dos fuentes IoT |
| [Limpieza de ventas retail en Databricks](https://github.com/jaossandon/limpieza-ventas-retail-databricks) | Depuración y validación de las ventas de tres sucursales, con bitácora de trazabilidad | 274 ventas válidas de 315 registros; sin marcar los atípicos, 7 de las 10 mayores ventas serían datos erróneos |

## Experiencia en datos e investigación

**Investigador Colaborador en Geofísica** · Proyectos de radar antártico e hidroacústica (remoto) · 2025 – presente

- Procesamiento y análisis de datos de radar en la Antártica en Python.
- Análisis de registros de hidrófono para la caracterización de sedimentos: filtrado, análisis espectral y extracción de características.
- Desarrollo de flujos de procesamiento reproducibles y visualización de resultados.

**Programador y Analista de Datos (freelance)** · Chile · 2022 – presente

- Desarrollo de soluciones de datos en Python, R, MATLAB y SQL para banca, retail y consultoría.
- Aplicación de modelos estocásticos, de machine learning y de deep learning, y procesamiento de datos.
- Migración de sistemas legacy a entornos modernos e integración de servicios.
- Limpieza, procesamiento y visualización de datos con Power BI y Tableau.

**Asistente Científico, Departamento de Glaciología** · CEAZA, La Serena (remoto) · 2024 – marzo 2025

- Análisis de datos atmosféricos y climáticos con Python y R.
- Aplicación de modelos estocásticos, de machine learning y de deep learning, y procesamiento de datos.
- Modelación atmosférica con WRF y análisis de datos geoespaciales.
- Apoyo en la redacción de proyectos científicos e implementación de soluciones de datos.

**Asistente de Investigación** · CECS, Valdivia · 2014 – 2017

- Monitoreo glacio-hidrológico en los Andes centrales.
- Recolección y análisis de datos meteorológicos y GPS.
- Modelación atmosférica con WRF y análisis geoespacial.

## Experiencia docente

**Docente de Física y Matemática** · Liceo Bicentenario Padre Alberto Cruchaga de Pica · 2026 – presente

- Física: segundo medio y diferenciado de Física.
- Matemática: diferenciado de Pensamiento Computacional y Programación.
- Ciencias para la Ciudadanía.
- Elaboración de material propio: guías en LaTeX y animaciones con Manim.
- Análisis de datos con Python en el diferenciado de Pensamiento Computacional: [presentaciones finales de los estudiantes](https://github.com/jaossandon/presentaciones-pensamiento-computacional).

**Docente de Física y Matemática** · Colegio Internacional SEK, Las Condes · 2023

- Física: primero y segundo medio.
- Matemática: diferenciado de Probabilidades y Estadística Descriptiva e Inferencial.

**Docente de Física y Matemática** · Colegio Galileo, Quillota · 2022 (segundo semestre)

- Física: toda la enseñanza media.
- Matemática: diferenciados de Pensamiento Computacional y Programación, y de Límites, Derivadas e Integrales.
- Jefe de Departamento de Matemática.

**Docente de Física y Matemática** · CEIA Las Cruces · 2022 (primer semestre)

- Educación de personas jóvenes y adultas.

**Docente de Física y Matemática** · Liceo Diego de Almeida, El Salvador (Atacama) · 2021

- Física: enseñanza media.
- Matemática: Pensamiento Computacional; diferenciados de Pensamiento Computacional y Programación, y de Probabilidades y Estadística Descriptiva e Inferencial.

**Docente de Física y Matemática** · Colegio Escasce, Iquique · 2020

- Física y Matemática: toda la enseñanza media.

**Docente de Matemática** · Liceo Alcalde Sergio González Gutiérrez, Pozo Almonte · 2019

- Matemática: toda la enseñanza media.

**Docente de Matemática** · Instituto Duoc UC, sede San Carlos de Apoquindo · 2018

- Curso de Matemáticas Básicas para distintas carreras de ingeniería.

**Docente de Física** · Universidad Bolivariana, sede Iquique · 2017

- Cursos de Mecánica y de Electromagnetismo para Ingeniería en Prevención de Riesgos.

## Divulgación científica

Páginas interactivas de ciencias, desarrolladas en HTML y JavaScript:

- [Óptica: espejos y formación de imágenes](https://jaossandon.github.io/laboratorio-virtual/fisica/1-medio/optica/index.html)
- [Selección natural y evolución](https://jaossandon.github.io/laboratorio-virtual/biologia/1-medio/seleccion-natural/index.html)
- [Tabla periódica interactiva](https://jaossandon.github.io/laboratorio-virtual/herramientas/tabla-periodica/index.html)
- [Ribosoma: del ADN a la proteína](https://jaossandon.github.io/laboratorio-virtual/herramientas/ribosoma/index.html)

## Herramientas

- **Lenguajes:** Python, R, SQL, MATLAB.
- **Análisis y modelación:** pandas, NumPy, SciPy, statsmodels, scikit-learn, TensorFlow.
- **Visualización:** Seaborn, Matplotlib, Plotly, Power BI, Tableau.
- **Bases de datos y big data:** SQLite, MySQL, MongoDB, Neo4j, Apache Spark (PySpark, Spark SQL), Databricks.
- **Geociencias:** GeoPandas, QGIS, ArcGIS, ENVI, modelación atmosférica WRF.
- **Entorno de trabajo:** Jupyter, VS Code, Git y GitHub.

## Formación

- **Magíster en Data Science e Inteligencia Artificial** (online) · Universidad Andrés Bello · en curso
- **Diplomado en Data Science** · Universidad de Valparaíso · 2021
- **Licenciatura en Geofísica** · Universidad de Concepción · 2010 – 2015