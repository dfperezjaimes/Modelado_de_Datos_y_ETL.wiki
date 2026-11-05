# 🗄️ Conexión y Recursos del Proyecto (Caso RaSA)

Esta página centraliza la referencia a las fuentes de datos del **Caso RaSA (SaludAlpes)**, el diccionario de datos y la plantilla de código para que el equipo explore las tablas en PySpark.

---

## 1. Parámetros del Servidor de Base de Datos

En esta primera etapa (**P4: Entendimiento de Datos**), el equipo únicamente requiere conectarse en modo **lectura** a la base de datos de RaSA. 

Por seguridad de la infraestructura, los datos de acceso de red no se publican en texto plano en GitHub. Cada integrante debe consultarlos en el archivo oficial de credenciales y máquinas virtuales compartido por los profesores en Bloque Neón / Teams:

| Parámetro | Configuración | Origen del Dato |
| :--- | :--- | :--- |
| **Host / IP Servidor:** | `<HOST_ASIGNADO_UNIANDES>` | Consultar archivo Excel de accesos UniAndes. |
| **Puerto:** | `<PUERTO_ASIGNADO>` | Consultar archivo Excel de accesos UniAndes. |
| **Base de Datos Fuente:** | `RaSaTransaccional` | Base de datos oficial de sólo lectura con los datos de RaSA. |

> 🔒 **Nota de Seguridad:**  
> Ningún integrante debe subir a GitHub sus contraseñas, usuario personal ni nombres de bases de datos individuales.

---

## 2. Inventario de Tablas Fuente en `RaSaTransaccional`

Las 4 fuentes transaccionales que debemos explorar y auditar para el proyecto son:

| Código | Nombre de la Tabla en MySQL | Contenido / Grano | Rango Temporal |
| :---: | :--- | :--- | :---: |
| **F1** | `FuenteAreasDeServicio_Copia_E` | Cobertura geográfica de áreas de servicio por condados. | 2017 – 2019 |
| **F2** | `FuenteTiposBeneficio_Copia_E` | Catálogo de tipos de beneficio (EHB, límites, condiciones). | 2017 – 2019 |
| **F3** | `FuentePlanesBeneficio_Copia_E` | Oferta de planes de aseguradoras, redes y costos compartidos. | 2017 – 2018 |
| **F4** | `FuenteCondicionesDePago_Copia_E` | Condiciones de pago, deducibles, copagos y coseguros. | 2018 |

---

## 3. Plantilla de Conexión en PySpark (Notebooks del Equipo)

Copia y pega este bloque en tus notebooks para cargar las tablas de RaSA directamente a DataFrames de Spark:

```python
import os
from pyspark.sql import functions as f, SparkSession

# Parámetros de conexión (completar con los datos del archivo oficial de UniAndes)
db_user = 'su_usuario_uniandes'
db_psswd = 'su_contrasenia_uniandes'
db_host = 'host_del_excel'          # Consultar archivo de accesos
db_port = 8080                      # Consultar archivo de accesos
db_fuente = 'RaSaTransaccional'

jdbc_opciones = 'useConfigs=maxPerformance&connectTimeout=10000&socketTimeout=600000'
source_db_connection_string = f'jdbc:mysql://{db_host}:{db_port}/{db_fuente}?{jdbc_opciones}'

# Función estándar para leer tablas desde MySQL hacia Spark DataFrames
def obtener_dataframe_de_bd(sql_query):
    return spark.read.format('jdbc') \
        .option('url', source_db_connection_string) \
        .option('dbtable', sql_query) \
        .option('user', db_user) \
        .option('password', db_psswd) \
        .option('driver', 'com.mysql.cj.jdbc.Driver') \
        .load()

# Lectura de las 4 fuentes para la fase de entendimiento
df_areas = obtener_dataframe_de_bd('(SELECT * FROM FuenteAreasDeServicio_Copia_E) AS Temp_areas')
df_beneficios = obtener_dataframe_de_bd('(SELECT * FROM FuenteTiposBeneficio_Copia_E) AS Temp_ben')
df_planes = obtener_dataframe_de_bd('(SELECT * FROM FuentePlanesBeneficio_Copia_E) AS Temp_planes')
df_pagos = obtener_dataframe_de_bd('(SELECT * FROM FuenteCondicionesDePago_Copia_E) AS Temp_pagos')
```

---

## 4. Recursos y Enlaces del Proyecto

* 📚 **Diccionario Oficial de Datos:** [Descargar Diccionario.xlsx de RaSA](https://miad-modelo-datos.github.io/guias_MIAD/assets/Proyecto/Diccionario.xlsx)
* 💻 **Repositorio de Código del Equipo:** Rama `main` en GitHub para compartir los notebooks de análisis.
* 💬 **Canal de Soporte:** Canal oficial de Slack / Teams del curso para dudas técnicas con los tutores.