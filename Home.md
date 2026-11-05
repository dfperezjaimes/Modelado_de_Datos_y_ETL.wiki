# Proyecto: Sistema Analítico y Regulatorio para SaludAlpes (Caso RaSA)
**Maestría en Inteligencia Analítica de Datos (MIAD) &bull; Universidad de los Andes**  
**Curso:** Modelado de Datos y ETL &bull; **Semestre 1**

Bienvenido a la Wiki central del equipo de trabajo. Este espacio documenta de manera unificada el entendimiento de negocio, calidad de fuentes, arquitectura multidimensional (ROLAP), pipelines de ETL en PySpark y tableros analíticos orientados a la supervisión de planes de salud en Los Alpes.

---

### 👥 Integrantes del Equipo

| Nombres | Correo UniAndes |
| :--- | :--- |
| Maria Paula Escobar Ardila | mp.escobar@uniandes.edu.co |
| Ximena Meléndez | c.melendezv@uniandes.edu.co |
| Camila Pérez Cárdenas | a.perez36@uniandes.edu.co |
| Daniel Felipe Pérez Jaimes | df.perezj@uniandes.edu.co |

---

### 🎯 Contexto y Misión de RaSA
**RaSA** es el **Ente Regulador de Aseguradoras de Salud de los Alpes**. Ejerce funciones de **inspección, vigilancia y control** sobre los planes de beneficios ofertados anualmente por las aseguradoras, velando por la sana competencia, la transparencia, la cobertura territorial integral y la no vulneración del acceso a los Beneficios Esenciales de Salud (EHB).

### 💡 Propuesta Analítica Central del Equipo
> **"Análisis de accesibilidad financiera y cobertura territorial en Beneficios Esenciales de Salud (EHB)"**  
> Evaluar si los planes ofertados incluyen formalmente los beneficios exigidos por ley pero imponen barreras económicas indirectas (altos copagos, coseguros desmedidos o topes de visitas) que desincentivan la atención de pacientes crónicos o de alto costo.

---

### 🧭 Estructura de la Wiki
Usa la barra lateral derecha (`_Sidebar`) para navegar por los componentes del proyecto:
* **Conexión MySQL:** Parámetros de la base de datos compartida del equipo y fuentes transaccionales.
* **Entendimiento y Calidad:** Reglas de negocio, calidad en dimensiones ISO y perfilamiento de tablas.
* **Modelado y ETL:** Modelo multidimensional ROLAP y pipelines en PySpark.
* **Tablero de Control:** Visualizaciones analíticas y respuestas a las necesidades de RaSA.