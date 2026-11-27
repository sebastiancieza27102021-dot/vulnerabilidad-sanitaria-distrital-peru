# Vulnerabilidad sanitaria distrital en el Perú

Proyecto final de Programación para Análisis y Gestión de Datos II, Universidad Peruana de Ciencias Aplicadas.

**Autor:** Sebastián Alonso Cieza Campos

**Periodo analizado:** 2018–2023

## Objetivo

Identificar qué distritos conviene revisar primero al comparar los recursos sanitarios reportados y el lugar de fallecimiento de sus residentes. El análisis integra SINADEF, SUSALUD e INEI y usa K-means para agrupar distritos con perfiles similares. Cada fila del modelo representa un distrito identificado por su UBIGEO.

## Notebook

[Vulnerabilidad_sanitaria_distrital_Peru_2018_2023.ipynb](Vulnerabilidad_sanitaria_distrital_Peru_2018_2023.ipynb) reúne el análisis completo. Empieza con las reglas de limpieza y los controles del cruce territorial. Luego explica la cobertura, la exploración de las variables, la elección de dos grupos y la estabilidad del modelo. Finalmente genera la tabla de perfiles, la clasificación distrital y el mapa. Las celdas Markdown explican por qué se aplica cada paso y qué significa el resultado.

La [cartografía distrital simplificada](cartografia/peru_distritos_inei_2023.json) proviene de la [capa distrital actualizada al 2023 del INEI](https://ide.inei.gob.pe/). Sus polígonos representan límites referenciales. El mapa muestra los 539 distritos clasificados y deja en gris los distritos sin clasificación que tienen geometría en la capa.

## Resultados de referencia

El modelo clasificó **539 de 1 891 distritos (28,5 %)**. Estos distritos reunían el **66,3 % de la población proyectada en 2023**. La cobertura se debe interpretar como alcance del análisis.

| Indicador | Mayor prioridad para revisión | Menor prioridad relativa |
|---|---:|---:|
| Distritos | 360 | 179 |
| Mediana distrital de médicos reportados por cada 10 000 habitantes | 3,75 | 15,41 |
| Mediana distrital de camas reportadas por cada 10 000 habitantes | 0,00 | 18,72 |
| Promedio distrital de defunciones en domicilio o vía pública entre las de lugar conocido | 55,56 % | 42,04 % |

K-means obtuvo una silueta de **0,419** con dos grupos. Las inicializaciones alternativas coincidieron con la clasificación de referencia (ARI de 1,000). Con el criterio más estricto de cobertura quedaron 132 distritos en común y el ARI bajó a 0,667.

El primer perfil orienta dónde verificar la dotación efectiva y el acceso a los servicios. Las cifras de recursos corresponden a reportes de los establecimientos. El lugar de fallecimiento es un indicador indirecto, ya que la extracción de SINADEF carece de un campo que confirme la asistencia médica.

## Reproducir en Databricks

1. [Descarga el ZIP con los datasets de 2018–2023](https://raw.githubusercontent.com/sebastiancieza27102021-dot/vulnerabilidad-sanitaria-distrital-peru/datos-2018-2023/datasets-pagd-2018-2023.zip). Descomprímelo y carga su contenido en la raíz de un volumen de Unity Catalog. Conserva los nombres y las carpetas que vienen en el ZIP.

   | Fuente | Ruta relativa al volumen |
   |---|---|
   | SINADEF, Ministerio de Salud | `fallecidos_sinadef (2).csv`, con registros cuyo año va de 2018 a 2023 |
   | SUSALUD, reportes mensuales de recursos por IPRESS | `SUSALUD/{año}/`, con los CSV mensuales de 2018 a 2023 |
   | [INEI, proyecciones distritales de población](https://www.gob.pe/institucion/inei/informes-publicaciones/6894980-peru-poblacion-total-proyectada-al-30-de-junio-de-cada-ano-segun-departamento-provincia-y-distrito-2018-2025) | `Datos INEI/poblacion_distrital_2018_2026.xlsx` |

   Los registros de 2017 quedaron fuera del paquete. El Excel original del INEI incluye proyecciones hasta 2026, de las que el notebook usa 2018–2023.
2. Abre el repositorio como carpeta de Git de Databricks o importa el notebook y carga el archivo de cartografía. Usa cómputo compatible con **Unity Catalog Volumes**. Las primeras celdas instalan las versiones de las bibliotecas empleadas en la ejecución de referencia.
3. Configura `raiz_datos` con la ruta del volumen. Si Databricks no encuentra el JSON de cartografía junto al notebook, indica su ruta absoluta en `ruta_cartografia`. Puedes ajustar `ruta_resultados` a una carpeta con permisos de escritura. Por defecto, guarda las salidas en `Resultados_Proyecto_Publicacion_2018_2023/` dentro del volumen de datos.
4. Ejecuta las celdas en orden. Los resultados principales son `seleccion_paso_a_paso.csv`, `distritos_clasificados.csv`, `perfiles_lectura_gerencial.csv`, `04_mapa_distrital_peru.png` y `resumen_resultados.json`.
