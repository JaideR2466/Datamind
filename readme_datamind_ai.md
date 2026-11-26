# 🧠 DataMind AI — Agente Inteligente de Análisis de Datos

> **Automatiza • Comprende • Decide**  
> Transformando grandes volúmenes de datos en información útil, visualizaciones interactivas y recomendaciones estratégicas mediante Inteligencia Artificial.

---

## 📋 1. Descripción del Proyecto

**DataMind AI** es un agente de inteligencia artificial diseñado para facilitar el análisis, la interpretación y la visualización de conjuntos de datos. Su propósito es transformar datos sin procesar en conocimiento accionable mediante herramientas tecnológicas que identifican patrones, tendencias, anomalías y oportunidades de mejora.

La plataforma permite cargar archivos en formatos **Excel (`.xlsx`, `.xls`)** y **CSV (`.csv`)**, diagnosticar y limpiar errores automáticamente, calcular indicadores estadísticos, generar gráficas interactivas y dialogar con un asistente conversacional sobre los hallazgos.

---

## 🎯 2. Problema que Soluciona

Actualmente, muchas personas, estudiantes y empresas manejan grandes cantidades de datos, pero no siempre cuentan con los conocimientos técnicos o las herramientas adecuadas para interpretarlos correctamente. Esto ocasiona:

* 🔍 Dificultad para encontrar información relevante entre miles de registros.
* ⏳ Pérdida de tiempo realizando cálculos y limpieza manual en hojas de cálculo.
* ⚠️ Errores humanos al organizar, filtrar y procesar datos.
* 📉 Dificultad para identificar tendencias ocultas y patrones de comportamiento.
* 🧭 Toma de decisiones basada en información incompleta o desactualizada.

**DataMind AI** resuelve estas barreras automatizando todo el ciclo de análisis de datos en una interfaz intuitiva y accesible.

---

## 🏆 3. Objetivos

### Objetivo General
Desarrollar un agente de inteligencia artificial capaz de procesar, analizar e interpretar conjuntos de datos, generando estadísticas, visualizaciones y recomendaciones que faciliten la comprensión de la información y la toma de decisiones.

### Objetivos Específicos
1. **Permitir la carga de archivos** en formatos Excel (`.xlsx`, `.xls`) y CSV (`.csv`).
2. **Identificar y depurar** valores vacíos, registros duplicados e inconsistencias.
3. **Analizar datos** mediante métodos estadísticos descriptivos (media, mínimo, máximo, desviación estándar).
4. **Generar gráficas e indicadores** de forma automática e interactiva.
5. **Incorporar un asistente conversacional** para responder preguntas en lenguaje natural sobre los datos.
6. **Proporcionar recomendaciones** accionables basadas en los resultados obtenidos.

---

## ⚙️ 4. ¿Cómo Funciona? (Pipeline de 5 Etapas)

El agente opera mediante un flujo secuencial automatizado de cinco etapas principales:

| Etapa | Nombre | Descripción |
| :--- | :--- | :--- |
| **01** | **Entrada** | El usuario carga un archivo Excel o CSV (o selecciona un dataset de ejemplo). |
| **02** | **Procesamiento** | El sistema detecta tipos de variables, identifica nulos/duplicados y limpia los datos. |
| **03** | **Análisis** | Calcula métricas estadísticas clave y agrupa categorías para detectar patrones. |
| **04** | **Interpretación** | El motor de IA traduce los indicadores numéricos a conclusiones comprensibles. |
| **05** | **Resultados** | Presenta gráficas interactivas, chat inteligente, recomendaciones e informes exportables. |

---

## ✨ 5. Funcionalidades Principales

* **📂 Carga de Archivos Multi-formato:** Importación directa desde archivos `.csv`, `.xlsx` y `.xls` sin necesidad de servidor backend.
* **🧹 Diagnóstico y Limpieza Inteligente:** Cálculo de índice de calidad de datos, detección de filas duplicadas y celdas vacías, con depuración e imputación automática a un clic.
* **📊 Análisis Estadístico Automatizado:** Cálculo instantáneo de total de registros, promedio (media), valor mínimo, valor máximo y desviación estándar por variable.
* **📈 Visualización Interactiva:** Gráficas dinámicas (Barras, Líneas de tendencia y Dona) con selección libre de ejes y métricas.
* **💬 Asistente Conversacional DataMind AI:** Chat integrado capaz de responder consultas sobre estadísticas, calidad de datos, extremos y estrategias de mejora.
* **📄 Exportación e Informes Ejecutivos:** Descarga del dataset depurado en formato CSV y generación de reportes ejecutivos listos para imprimir o guardar en PDF.

---

## 🛠️ 6. Tecnologías Utilizadas

| Tecnología | Aplicación en el Proyecto | Estado |
| :--- | :--- | :--- |
| **HTML5, CSS3 & Tailwind CSS** | Estructura semántica y diseño moderno responsivo (*Dark Glassmorphism*). | ✅ Implementado |
| **JavaScript (ES6+)** | Motor de procesamiento en cliente, limpieza de datos y lógica del chat IA. | ✅ Implementado |
| **Chart.js** | Renderizado de gráficas interactivas y dinámicas. | ✅ Implementado |
| **SheetJS (XLSX)** | Lectura y exportación nativa de archivos Excel y CSV en el navegador. | ✅ Implementado |
| **Netlify** | Despliegue y alojamiento web continuo. | ✅ Listo para Deploy |
| **Python, Pandas & Streamlit** | Escalabilidad backend para procesamiento masivo y analítica avanzada. | 🔜 Roadmap |
| **Scikit-learn & APIs LLM** | Modelos predictivos, detección de anomalías e IA generativa avanzada. | 🔜 Roadmap |

> **Nota:** La versión actual (`v1.0`) es 100% autónoma en un único archivo `index.html`, lo que permite ejecutarla localmente o desplegarla en Netlify de forma inmediata.

---

## 🚀 7. Instalación y Uso

### Ejecución Local
No requiere instalación de dependencias ni servidores adicionales:
1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` directamente en cualquier navegador web moderno (Chrome, Edge, Firefox, Safari).
3. Arrastra tu propio archivo `.csv` o `.xlsx` o prueba con los datasets precargados.

### Despliegue en Netlify
1. Crea una cuenta gratuita en [Netlify](https://www.netlify.com/).
2. Arrastra la carpeta del proyecto (que contiene `index.html` y `README.md`) a **Netlify Drop**, o conecta tu repositorio de GitHub.
3. ¡Listo! Tu plataforma estará en línea con certificado SSL gratuito.

---

## 👥 8. Público Objetivo e Impacto

* **🎓 Académico:** Facilita el aprendizaje práctico de estadística y análisis de datos para estudiantes universitarios, docentes e investigadores.
* **🏢 Empresarial:** Ayuda a pymes y emprendimientos a interpretar ventas, inventarios, clientes y rendimiento operativo.
* **💻 Tecnológico y Social:** Democratiza el acceso a herramientas de inteligencia de datos para personas sin formación técnica avanzada.

---

## 🔮 9. Mejoras a Futuro (Roadmap)

* [ ] Incorporar análisis predictivo y pronósticos de series temporales con Machine Learning.
* [ ] Soporte para archivos masivos (*Big Data*) mediante backend en Python/Pandas.
* [ ] Conexión directa con bases de datos externas (PostgreSQL, MySQL, Google Sheets).
* [ ] Detección automática de valores atípicos (*outliers*) y anomalías estadísticas.
* [ ] Comparación simultánea entre múltiples archivos y periodos.
* [ ] Creación de gráficos personalizados mediante instrucciones en lenguaje natural.

---

## 📄 Licencia

Proyecto desarrollado con fines académicos, tecnológicos y empresariales bajo licencia **MIT**.