# Data Warehouse & Pipeline ETL Multi-Fuente (SQL Server + SSIS + SSAS + Power BI)

Implementación integral de una solución de Inteligencia de Negocios (BI) y almacenamiento de datos desarrollada para la materia **Base de Datos 2** — *Tecnicatura Universitaria en Inteligencia Artificial (UNR)*.

---

## Arquitectura de la solución

El sistema integra datos provenientes de fuentes heterogéneas (**XML, TXT, XLS, SQL Server y MySQL**) mediante un flujo **ETL** estructurado en tres capas hasta su explotación analítica:

1. **Capa Staging:** Ingesta cruda y homologación de tipos desde múltiples orígenes de datos.
2. **Capa Intermedia (Transformación):** Limpieza, deduplicación, validación de reglas de negocio y resolución de claves subrogadas mediante paquetes **SQL Server Integration Services (SSIS)**.
3. **Data Warehouse (Modelo Dimensional):** Esquema optimizado para consultas analíticas (tablas de hechos y dimensiones).
4. **Explotación Analítica y Visualización:** Modelado multidimensional en **SQL Server Analysis Services (SSAS)**, resolución de 15+ consultas SQL de negocio y tableros interactivos en **Power BI**.

---

## Modelo Dimensional

![Diagrama del Data Warehouse](docs/DIAGRAMA.png)

---

## Descarga del proyecto completo

Debido al tamaño de los paquetes de integración, bases de datos y archivos de Power BI, la solución completa (solución SSIS/SSAS, scripts SQL, backups `.bak` y tablero `.pbix`) se encuentra alojada en Google Drive:

* [Acceder a la carpeta completa del proyecto (Google Drive)](https://drive.google.com/drive/folders/1aPHrsxZi9utELOZ6ywnfuiSWt0UMklTQ?usp=sharing)
---

## Stack Tecnológico

* **Motor de Base de Datos:** Microsoft SQL Server (SSMS)
* **ETL & Orquestación:** SQL Server Integration Services (SSIS) / Visual Studio SSDT
* **Modelado Analítico (OLAP):** SQL Server Analysis Services (SSAS)
* **Visualización:** Microsoft Power BI
* **Fuentes integradas:** SQL Server, MySQL, Excel (`.xls`), XML y archivos planos (`.txt`)
