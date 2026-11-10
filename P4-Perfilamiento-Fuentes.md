> 📓 **Notebook de Ejecución y Pruebas en PySpark:**  
> Puedes consultar el código reproducible, queries y resultados completos en:  
> 👉 [Ver Entregable Proyecto RaSA.ipynb en el Repositorio](https://github.com/dfperezjaimes/Modelado_de_Datos_y_ETL/blob/main/00%20-%20Proyecto_Grupo6/P4%20-%20Entendimiento%20de%20Datos/Entregable%20Proyecto%20RaSA.ipynb)

---
## 1. Inventario y Significado de una Fila (Grano)
| Fuente de Datos | Registros | Columnas | Significado de una Fila (Grano) |
| :--- | :---: | :---: | :--- |
| `FuenteAreasDeServicio_Copia_E` | 188.815 | 8 | Representa un área de servicio en un condado y estado específico, con su población actual, área en millas cuadradas y densidad poblacional. |
| `FuenteTiposBeneficio_Copia_E` | 1.488 | 9 | Representa un tipo de beneficio de salud y sus condiciones regulatorias anuales (cobertura, límite cuantitativo, unidad y exclusión de desembolsos máximos). |
| `FuentePlanesBeneficio_Copia_E` | 36.036 | 10 | Representa la oferta de un beneficio médico en un plan de salud, para un área de servicio, con sus condiciones de copago, coseguro y cantidad límite en una fecha dada. |
| `FuenteCondicionesDePago_Copia_E` | 31 | 3 | Representa una condición y descripción aplicable a las tarifas de copago o coseguro. |
---
## 2. Validación de Reglas de Negocio RaSA
1. **Cobertura de Condados:** Con la fuente actual no es posible verificar si se cubren todos los condados del país al no contar con el catálogo geográfico nacional maestro.
2. **Límites Cuantitativos:** Se evidenciaron inconsistencias en la relación temporal entre las condiciones históricas de los beneficios y los planes.
3. **Ventana Temporal:** Las fuentes solo contienen datos para 2017 y 2018; carecen del año 2019.
4. **Volumetría de Beneficios y Áreas:** Se hallaron 5.409 identificadores únicos de áreas de servicio (más valores nulos) y 178 tipos de beneficios (8 más que los 170 esperados).
5. **Topes Máximos:** El copago máximo para 2018 fue de **$3.500** (superando los $3.300 teóricos), y el coseguro máximo fue del 100%.
6. **Conteo de Planes:** Se encontraron 203 planes únicos en 2017 y 287 en 2018.
7. **Condiciones de Pago:** Asumiendo homónimos (`Copagado` = `Copago`), existen 15 condiciones de copago y 5 de coseguro.
---
## 3. Conclusiones de Calidad (4 Dimensiones)
* **Completitud:** Nulos críticos detectados en `IdAreaDeServicio_T` (6.288) e `IdGeografia_T` (6.378) en áreas; y 2.086 nulos en `IdTipoBeneficio_T` y 2.041 en `IdAreaDeServicio_T` en planes.
* **Unicidad:** Se detectaron 43.573 registros duplicados en áreas de servicio y 8.493 en planes de beneficios.
* **Consistencia:** 1.098 áreas de servicio y 108 tipos de beneficio presentes en planes son huérfanos (no existen en sus tablas maestras).
* **Validez:** Corrección requerida por error demográfico con terminación `0001` (poblaciones de 47 mil millones de habitantes), áreas con superficie negativa y fechas atípicas (1800 y 1920).
---
## 4. Matriz de Viabilidad Analítica para RaSA
| Requerimiento Analítico | Viabilidad | Acciones Técnicas Requeridas |
| :--- | :---: | :--- |
| **1. Comportamiento Desleal** | Viable | Evaluar dispersión (> 20%) de copago/coseguro a nivel de `IdProveedor_T`. |
| **2. Cobertura de Planes** | Viable con salvedades | Medir cobertura relativa sobre condados registrados (no cubre el 100% del país). |
| **3. Concentración de Planes** | Viable tras limpieza | Requiere truncar el sufijo `0001` de población y corregir áreas negativas. |
| **4. Evolución de Costos** | Viable (2017-2018) | Acotado a los dos años disponibles en las fuentes transaccionales. |