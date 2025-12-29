# customer-support-ticket-priority-audit

## Auditoría de criterios de impacto y factores contextuales

### 🧠 Descripción del proyecto

Este proyecto analiza un conjunto de tickets de soporte técnico con el objetivo de evaluar cómo distintos factores técnicos y organizacionales influyen en la clasificación de prioridad (baja, media, alta).

El enfoque principal no es entrenar un modelo predictivo, sino auditar la lógica de priorización, identificando patrones, posibles sesgos contextuales y oportunidades de mejora en la asignación de impacto.

El dataset es 100% sintético, diseñado para fines educativos y de benchmarking, y simula escenarios realistas de mesas de ayuda en empresas de distintos tamaños e industrias.

### 🎯 Objetivos del análisis

Comprender cómo se distribuyen las prioridades de los tickets.

Analizar el impacto real de los tickets (clientes afectados, caídas, incidentes).

Evaluar la influencia de factores contextuales:

tamaño de la empresa

rol del solicitante

canal de comunicación

región

Detectar posibles desalineaciones entre impacto técnico y prioridad asignada.

Proponer recomendaciones de mejora desde una perspectiva operativa.

### 🗂️ Contenido del análisis

El proyecto se estructura en tres grandes bloques:

### 1️⃣ Análisis Exploratorio (EDA)

Distribución de prioridades.

Impacto promedio por tipo de ticket.

Relación entre prioridad y métricas técnicas (clientes afectados, downtime, flags críticos).

### 2️⃣ Análisis Contextual

Prioridad según:

tamaño de la empresa

rol del solicitante

canal de ingreso del ticket

Identificación de patrones organizacionales que influyen en la clasificación.

### 3️⃣ Conclusiones y Recomendaciones

Evaluación crítica del esquema de priorización.

Identificación de posibles sesgos no técnicos.

Sugerencias para auditar y mejorar el proceso de asignación de prioridad.

### 📌 Principales conclusiones

Los tickets de prioridad alta presentan un impacto significativamente mayor en términos de clientes afectados.

Las empresas grandes concentran una mayor proporción de tickets de prioridad media y alta.

Los roles gerenciales tienden a reportar tickets con mayor prioridad asignada.

Los canales directos (teléfono y chat) están más asociados a tickets de mayor prioridad.

La prioridad no depende únicamente del impacto técnico, sino también de factores organizacionales y operativos.

Estos hallazgos sugieren oportunidades para auditar y refinar los criterios de priorización, alineándolos mejor con métricas objetivas de impacto.

### 📓 Notebook interactiva (Kaggle)

👉 El análisis completo puede visualizarse sin descargar ni ejecutar código desde Kaggle:

🔗 [Ver notebook en Kaggle] (https://www.kaggle.com/code/lucaexequielfarias/customer-support-ticket-priority-audit)

Esto permite revisar el proyecto de forma directa, incluso para perfiles no técnicos.

🛠️ Herramientas utilizadas

Python (pandas, numpy, matplotlib, seaborn)

Jupyter Notebook

SQLite (para estructuración y consultas)

Kaggle Notebooks (visualización pública)

ℹ️ Notas

El dataset es sintético y no contiene información real ni sensible.

El foco del proyecto es analítico y conceptual, no predictivo.

El análisis está orientado a roles de Data Analyst, IT Analyst y Soporte / Operaciones.
