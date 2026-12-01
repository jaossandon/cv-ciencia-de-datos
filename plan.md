# Plan: repositorio-currículum

## Objetivo
Un repositorio cuyo README funcione como currículum técnico, orientado al cargo
de Data Scientist SSR. Cada competencia enlaza directamente a la evidencia
(sección, notebook, consulta SQL o figura) dentro de los repositorios de
proyectos. El enlace a este repositorio va en el CV en PDF, junto al correo y
el celular.

## Nombre
cv-ciencia-de-datos

## Estructura del repositorio
cv-ciencia-de-datos/
├── README.md     # el currículum
└── plan.md

Sin código ni dependencias. Las figuras se muestran enlazando las imágenes que
ya están en cada repositorio de proyecto, sin duplicarlas.

## Secciones del README
1. Encabezado: nombre, título profesional y correo.
2. Perfil: cuatro a cinco líneas sobre modelos predictivos y descriptivos,
   estadística, documentación y presentación de resultados a áreas no técnicas.
3. Competencias y evidencia: tabla Competencia | Qué demuestra | Dónde verlo.
   - Bases de datos y SQL
   - Extracción, limpieza y validación de datos
   - Análisis exploratorio de datos
   - Visualización con Seaborn
   - Análisis geoespacial con GeoPandas
   - Documentación y comunicación de resultados
4. Proyectos: una ficha por repositorio con la pregunta, los datos, los
   métodos, un resultado principal con su número y una figura.
5. Experiencia en datos e investigación: investigación geofísica, trabajo
   freelance, CEAZA y CECS.
6. Experiencia docente: los nueve cargos, de 2017 a la fecha, con los cursos
   y diferenciados de cada establecimiento.
7. Divulgación científica: páginas interactivas de óptica, selección natural,
   tabla periódica y ribosoma.
8. Herramientas: lenguajes, librerías y software.
9. Formación: Magíster en Data Science e Inteligencia Artificial (en curso),
   Diplomado en Data Science y Licenciatura en Geofísica.

## Regla de crecimiento
Solo aparece lo terminado. Al cerrar cada nuevo repositorio se agrega su fila
en la tabla de competencias y su ficha en Proyectos, en un commit propio. Las
animaciones se agregan a Divulgación científica cuando su repositorio esté
publicado.

## Fase 2: CV en PDF compatible con ATS
Una columna, texto seleccionable, sin tablas ni íconos, encabezados estándar,
hipervínculos activos y palabras clave del cargo. El enlace de GitHub apunta a
este repositorio.

## Competencias y evidencia

| Competencia | Qué demuestra | Dónde verlo |
|---|---|---|
| Bases de datos y SQL | Modelo relacional en SQLite con tablas de dimensiones y de hechos, vistas reutilizables y consultas con CTE, JOIN y funciones de ventana (`LAG`, `RANK`) | [Esquema](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/sql/schema.sql) · [Vistas](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/sql/vistas.sql) · [Consultas](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/tree/main/sql/consultas) · [Notebook](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/notebooks/02_base_de_datos_y_consultas_sql.ipynb) |
| Extracción, limpieza y validación de datos | Doce anuarios en Excel convertidos a formato largo; 30.213 registros, con el 99,78 % de los bloques cuadrando con los totales publicados | [Metodología](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql#metodología) · [Notebook](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/notebooks/01_extraccion_y_validacion.ipynb) |
| Análisis exploratorio de datos | Siete preguntas de negocio respondidas con indicadores de frecuencia, gravedad y mortalidad por sector, región, sexo, tamaño de empresa y mutualidad | [Resultados clave](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql#resultados-clave) |
| Visualización con Seaborn | Estilo gráfico unificado y funciones de gráficos reutilizables | [Notebook](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/notebooks/03_visualizacion_y_mapas.ipynb) · [Código](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/src/graficos.py) |
| Análisis geoespacial con GeoPandas | Unión de indicadores regionales con la cartografía oficial y mapas coropléticos | [Mapas](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/figuras/03_mapas_regionales.png) · [Código](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/blob/main/src/mapas.py) |
| Documentación y comunicación de resultados | README con problema, datos, metodología, resultados con cifras, limitaciones e instrucciones de reproducción | [README del proyecto](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql#readme) |

## Proyectos

### Accidentabilidad laboral en Chile: base de datos SQL y análisis exploratorio (2014–2025)

[Ver repositorio](https://github.com/jaossandon/accidentabilidad-laboral-chile-eda-sql)

- **Pregunta:** dónde se concentran la frecuencia y la gravedad de los accidentes laborales en Chile, y cómo se compara la ACHS con las demás mutualidades.
- **Datos:** anuarios estadísticos de la Superintendencia de Seguridad Social (SUSESO), 2014 a 2025, y cartografía regional oficial de la Biblioteca del Congreso Nacional.
- **Métodos:** extracción y validación de cuadros en Python, base de datos SQLite con vistas y funciones de ventana, análisis exploratorio con Seaborn y mapas coropléticos con GeoPandas.
- **Resultado principal:** la tasa de accidentabilidad de las mutualidades bajó de 4,99 % en 2014 a 3,37 % en 2025, y frecuencia y gravedad no coinciden: minería tiene la menor tasa de accidentes, pero accidentes largos y mortales.

![Mapas regionales de accidentabilidad](https://raw.githubusercontent.com/jaossandon/accidentabilidad-laboral-chile-eda-sql/main/figuras/03_mapas_regionales.png)
