# 🧠 Clasificación de Notas Clínicas para Detección Temprana de Afecciones  
### _Enfoque ético, explicabilidad y mitigación de sesgos_

---

## 📘 Descripción del proyecto
Este proyecto implementa un sistema de **Procesamiento de Lenguaje Natural (NLP)** capaz de **clasificar notas clínicas** según su nivel de gravedad médica:  
- 🩺 **Leve**  
- ⚠️ **Moderado**  
- 🚨 **Severo**

El objetivo es **asistir a profesionales de la salud** en la detección temprana de afecciones, mejorando la priorización de pacientes y reduciendo riesgos, **integrando principios éticos y mecanismos de mitigación de sesgos**.

---

## 🎯 Objetivo general
Desarrollar un sistema de NLP que clasifique notas clínicas (síntomas, diagnósticos, descripciones médicas) según su **gravedad clínica**, aplicando buenas prácticas de:
- Preprocesamiento lingüístico.  
- Modelado responsable.  
- Evaluación de sesgos lingüísticos y sociales.  
- Explicabilidad de las predicciones mediante herramientas interpretables (LIME, SHAP).

---

## 🧩 Estructura del repositorio
├── Actividad.ipynb # Notebook principal con desarrollo del modelo  
├── dataset.csv # Dataset simulado de notas clínicas 
├── requirements.txt # Dependencias del proyecto  
└── README.md # Documentación del proyecto  

---

## ⚙️ Fases del desarrollo

### 1️⃣ Preprocesamiento
- Recolección o simulación de **100+ notas clínicas** con metadatos (edad, género, tipo de afección).  
- Aplicación de técnicas clásicas de NLP:  
  - Tokenización  
  - Lematización  
  - Eliminación de stopwords  
- Representaciones vectoriales: **TF-IDF** y **Word Embeddings (Word2Vec / FastText)**

---

### 2️⃣ Modelado
Entrenamiento y comparación de dos modelos de clasificación:  
- 🧮 **XGBoost** (baseline tradicional)  
- 🤖 **Transformer preentrenado (BERT base)** para análisis contextual profundo.  

Métricas de evaluación: **precision**, **recall**, **F1-score** por clase.

---

### 3️⃣ Evaluación de sesgos
- Análisis estratificado por **género y rango etario**.  
- Identificación de posibles sesgos lingüísticos o sociales.  
- Propuesta de **mitigación de sesgos** y evaluación de impacto.

---

### 4️⃣ Reflexión ética y explicabilidad
El proyecto incorpora una sección dedicada a:
- Justificación del modelo y su **responsabilidad social**.  
- Riesgos éticos identificados (uso de datos sensibles, sesgos algorítmicos, interpretabilidad).  
- Aplicación de **LIME / SHAP** para explicar decisiones del modelo y fomentar la confianza en su uso clínico.

---

## 📊 Resultados esperados
- Comparativa entre modelos tradicionales y BERT.  
- Métricas balanceadas por clase.  
- Informe ético con observaciones de sesgos y mitigación aplicada.  
- Visualizaciones interpretables de decisiones del modelo.

---

## 🧰 Tecnologías empleadas
| Categoría | Herramientas |
|------------|---------------|
| Lenguaje | Python |
| NLP | Scikit-learn, NLTK, SpaCy, Transformers (Hugging Face) |
| Modelos | XGBoost, BERT |
| Explicabilidad | LIME, SHAP |
| Análisis | Pandas, NumPy, Matplotlib, Seaborn |
| Ética / Sesgos | métricas personalizadas |

---

## 🤝 Autor
**Javier Ignacio Medina Muñoz**  
💼 [LinkedIn](https://www.linkedin.com/in/javier-ignacio-medina-muñoz)  
🐙 [GitHub](https://github.com/jimm212)

---