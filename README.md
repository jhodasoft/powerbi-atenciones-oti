# 📊 BI – Atenciones OTI (UNAP)

Este proyecto contiene el **modelo de datos** y el **tablero en Power BI** que muestran los principales indicadores de las atenciones realizadas por la **Oficina de Tecnologías de la Información (OTI)** de la **Universidad Nacional de la Amazonía Peruana (UNAP)**.

---

## 🏛️ Contexto
La OTI de la UNAP gestiona múltiples solicitudes y atenciones de usuarios. Este tablero de Business Intelligence fue diseñado para:
- Monitorear el volumen de atenciones.
- Analizar tiempos de respuesta y resolución.
- Identificar tendencias y patrones de demanda.
- Facilitar la toma de decisiones basada en datos.

---

## ⚙️ Tecnologías utilizadas
- **Power BI Desktop** → visualización y tablero interactivo.  
- **Tabular Editor** → exportación del modelo semántico (para control de versiones).  
- **Git & GitHub** → versionado y documentación del proyecto.  
- **SQL Server** → fuente transaccional de datos.  

---

## 🚀 Cómo usar este repositorio
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/TU-USUARIO/bi-atenciones-oti.git
   ```
2. Abrir la carpeta `modelo/` en **Tabular Editor** para explorar el modelo semántico.  
3. Si deseas visualizar el tablero:
   - Abrir el archivo `.pbix` correspondiente en **Power BI Desktop** (no incluido en este repo por buenas prácticas).  
   - Conectar las fuentes de datos necesarias.  

---

## 📁 Estructura del repositorio
```
📂 modelo
 ┣ 📂 cultures          # Configuración de idiomas
 ┣ 📂 relationships     # Relaciones entre tablas
 ┣ 📂 tables            # Definición de tablas y medidas
 ┗ 📄 database.json     # Definición principal del modelo tabular
📄 .gitignore           # Archivos y extensiones excluidas (ej. .pbix)
📄 README.md            # Documentación del proyecto
```

---

## 📈 Indicadores principales
- Total de atenciones.  
- Distribución por tipo de solicitud.  
- Tiempo promedio de resolución.  
- Tendencia de atenciones por mes/año.  
- Segmentación por facultad o unidad.  

---

## 🔒 Notas importantes
- El archivo `.pbix` **no está incluido** para proteger credenciales y mantener el repositorio ligero.  
- El control de versiones se realiza sobre el modelo exportado en formato tabular (`database.json`).  
- Para reproducir el tablero, deberás conectarlo a tus propias fuentes de datos.  

---

✍️ Autor: Jhonny Dante  
📅 Proyecto BI – Universidad Nacional de la Amazonía Peruana
