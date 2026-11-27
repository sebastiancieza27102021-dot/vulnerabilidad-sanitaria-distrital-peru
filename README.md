Descarga el ZIP, descomprímelo y carga su contenido en la raíz de un volumen de Unity Catalog. Configura la ruta de ese volumen en el parámetro `raiz_datos` del notebook.

| Archivo o carpeta | Contenido |
|---|---|
| `fallecidos_sinadef (2).csv` | 971 488 líneas de la copia de trabajo con año 2018–2023, más el encabezado |
| `SUSALUD/2018/` a `SUSALUD/2023/` | 72 CSV de reportes mensuales de recursos por IPRESS |
| `Datos INEI/poblacion_distrital_2018_2026.xlsx` | Libro original de proyecciones que el notebook consulta para 2018–2023 |

El recorte de SINADEF conserva los nombres de columnas y los valores de las filas seleccionadas. El Excel y los CSV de SUSALUD se incluyen con su contenido de origen.

## Fuentes

- Ministerio de Salud, Sistema Informático Nacional de Defunciones. [Publicación en la Plataforma Nacional de Datos Abiertos](https://www.datosabiertos.gob.pe/dataset/informaci%C3%B3n-de-fallecidos-del-sistema-inform%C3%A1tico-nacional-de-defunciones-sinadef-ministerio), [Open Data Commons Attribution 1.0](https://opendatacommons.org/licenses/by/1-0/).
- Superintendencia Nacional de Salud, SETI-IPRESS, Tabla A de recursos en salud.
- Instituto Nacional de Estadística e Informática. [Proyecciones distritales de población al 30 de junio, 2018–2026](https://www.gob.pe/institucion/inei/informes-publicaciones/6894980-peru-poblacion-total-proyectada-al-30-de-junio-de-cada-ano-segun-departamento-provincia-y-distrito-2018-2025).

**SHA-256 del ZIP** `6ae69c057f5b651d8690b8e6f113c62b2aed0ab47266d28871c085951ae02983`
