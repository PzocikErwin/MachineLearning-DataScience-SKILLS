# 🧠 Guía Teórica de Machine Learning y Selección de Modelos

Esta guía consolida la taxonomía de Machine Learning, los tipos de modelos disponibles, sus clasificaciones, pros/contras y una guía de selección para cada finalidad. Sirve como referencia teórica para la toma de decisiones arquitectónicas en proyectos de Ciencia de Datos.

---

## 🗺️ 1. Taxonomía General de Machine Learning

```mermaid
graph TD
    ML[Machine Learning] --> Supervised[1. Aprendizaje Supervisado]
    ML --> Unsupervised[2. Aprendizaje No Supervisado]
    ML --> SemiSupervised[3. Semi-Supervisado / Self-Supervisado]
    ML --> RL[4. Aprendizaje por Refuerzo]

    Supervised --> Classification[Clasificación - Categorías]
    Supervised --> Regression[Regresión - Valores Continuos]

    Unsupervised --> Clustering[Agrupamiento - Estructura]
    Unsupervised --> DimReduction[Reducción de Dimensionalidad]
    
    RL --> Policy[Optimización de Decisiones / Agentes]
```

---

## 🏷️ 2. Aprendizaje Supervisado: Clasificación

**Finalidad**: Predecir una etiqueta o categoría discreta ($y \in \{0, 1\}$ o $y \in \{C_1, C_2, \dots, C_k\}$).

### Modelos Clave e Indicaciones

| Modelo | Cuándo Usarlo (Finalidad) | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Regresión Logística** | Clasificación binaria rápida, línea base (baseline) interpretativa. | Extremadamente rápido, probabilístico, fácil de interpretar. | Asume linealidad entre variables y el log-odds de la salida. |
| **Árboles de Decisión** | Cuando se requiere máxima interpretabilidad visual del flujo de decisión. | No requiere escalado de variables, captura relaciones no lineales. | Propenso al sobreajuste (overfitting) si no se limita la profundidad. |
| **Random Forest** | Clasificación robusta en conjuntos de datos medianos con variables tabulares complejas. | Reduce el sobreajuste mediante bagging, maneja datos ruidosos o vacíos. | Lento en inferencia de alta frecuencia; caja negra relativa. |
| **Gradient Boosting** *(XGBoost / LightGBM / CatBoost)* | Máxima precisión en datos tabulares (competencias, analítica de negocio). | Rendimiento estado del arte en tablas, maneja nulos, hiper-optimizable. | Sensible a hiperparámetros, propenso al sobreajuste si no se regula. |
| **Support Vector Machines (SVC)** | Datos pequeños/medianos con muchas dimensiones (ej. texto clásico o genómica). | Excelente en espacios de alta dimensionalidad mediante trucos de kernel. | Ineficiente en grandes conjuntos de datos ($O(N^3)$ en entrenamiento). |
| **Naive Bayes** | Clasificación rápida de texto (filtrado de SPAM, análisis de sentimientos básico). | Extremadamente rápido, funciona bien con pocos datos. | Asume independencia absoluta entre variables (frecuentemente falso). |
| **Redes Neuronales (MLP)** | Cuando las relaciones son extremadamente complejas y no lineales, y hay abundantes datos. | Capacidad ilimitada de representación matemática de funciones. | Requiere muchos datos, lento de entrenar, nula interpretabilidad. |

---

## 📈 3. Aprendizaje Supervisado: Regresión

**Finalidad**: Predecir un valor numérico continuo ($y \in \mathbb{R}$).

### Modelos Clave e Indicaciones

*   **Regresión Lineal (OLS)**:
    *   *Finalidad*: Línea base rápida para tendencias lineales simples.
    *   *Pros/Contras*: Simple y rápido de entrenar; no captura relaciones no lineales y es sensible a colinealidad.
*   **Ridge / Lasso / ElasticNet**:
    *   *Finalidad*: Regresión lineal con regularización para evitar sobreajuste y realizar selección de variables (Lasso).
    *   *Pros/Contras*: Ridge ($L_2$) reduce varianza; Lasso ($L_1$) elimina variables redundantes haciendo sus coeficientes cero.
*   **Regresores basados en Árboles (Random Forest / Gradient Boosting Regressor)**:
    *   *Finalidad*: Regresión de alta precisión en datos tabulares complejos no lineales.
    *   *Pros/Contras*: No asumen relaciones lineales ni requieren escalado; no pueden extrapolar valores fuera del rango del set de entrenamiento.
*   **Support Vector Regressor (SVR)**:
    *   *Finalidad*: Regresión robusta a valores atípicos (outliers) en dimensiones altas.

---

## 👥 4. Aprendizaje No Supervisado: Agrupamiento (Clustering)

**Finalidad**: Agrupar muestras en clústeres homogéneos basándose en medidas de distancia o densidad, sin usar etiquetas.

```mermaid
graph TD
    ClusterTask[¿Qué tipo de clúster buscas?] --> KmeansCond[¿Clústeres esféricos e igual tamaño?]
    KmeansCond -- Sí --> KMeans[K-Means - Rápido, basado en distancia]
    KmeansCond -- No --> DensityCond[¿Formas arbitrarias y ruido?]
    
    DensityCond -- Sí --> DBSCAN[DBSCAN / HDBSCAN - Basado en densidad]
    DensityCond -- No --> HierCond[¿Estructura jerárquica/árbol?]
    
    HierCond -- Sí --> Agglomerative[Clustering Jerárquico]
    HierCond -- No --> GMM[Gaussian Mixture Models - Probabilístico]
```

### Detalle de Algoritmos

1.  **K-Means**:
    *   *Finalidad*: Agrupamiento rápido por centroides.
    *   *Limitación*: Requiere definir $K$ de antemano. Solo encuentra clústeres esféricos y es sensible a outliers.
2.  **DBSCAN / HDBSCAN**:
    *   *Finalidad*: Agrupamiento por densidad de puntos.
    *   *Pros*: Encuentra formas arbitrarias, detecta ruido/outliers de forma nativa. No requiere definir el número de clústeres.
3.  **Gaussian Mixture Models (GMM)**:
    *   *Finalidad*: Agrupamiento probabilístico (soft clustering).
    *   *Pros*: Permite que un punto pertenezca a varios clústeres con diferentes niveles de probabilidad. Captura clústeres elípticos.

---

## 📉 5. Aprendizaje No Supervisado: Reducción de Dimensionalidad

**Finalidad**: Reducir el número de variables de entrada para acelerar el entrenamiento, eliminar ruido, comprimir o visualizar los datos en 2D/3D.

*   **Principal Component Analysis (PCA)**:
    *   *Finalidad*: Reducción lineal preservando la máxima varianza. Excelente para preprocesar datos antes de modelar.
*   **t-SNE (t-Distributed Stochastic Neighbor Embedding)**:
    *   *Finalidad*: Visualización no lineal de clústeres en 2D o 3D.
    *   *Limitación*: Lento, no preserva distancias globales (solo locales). No se debe usar para entrenar modelos predictivos (solo para exploración visual).
*   **UMAP (Uniform Manifold Approximation and Projection)**:
    *   *Finalidad*: Alternativa moderna a t-SNE. Mucho más rápido, preserva mejor la estructura global de los datos y sirve tanto para visualización como para preprocesamiento.

---

## 🧠 6. Deep Learning: Arquitecturas y Finalidad

Cuando los datos dejan de ser puramente tabulares estructurados (imágenes, audio, texto largo, series complejas):

*   **Perceptrón Multicapa (MLP / Dense)**:
    *   *Finalidad*: Relaciones complejas en datos tabulares o capas de salida en redes complejas.
*   **Redes Convolucionales (CNN)**:
    *   *Finalidad*: Datos con estructura de cuadrícula (imágenes, video, espectrogramas de audio). Extrae características espaciales mediante filtros locales.
*   **Redes Recurrentes (LSTM / GRU)**:
    *   *Finalidad*: Datos secuenciales y series temporales con memoria de largo plazo.
*   **Transformers**:
    *   *Finalidad*: Procesamiento de Lenguaje Natural moderno (LLMs), visión por computadora (Vision Transformers) y secuencias masivas. Utiliza el mecanismo de **Auto-Atención** para analizar relaciones globales en paralelo sin depender del orden secuencial estricto.

---

## 🤖 6.5. IA Generativa y Agentes (Paradigma Moderno)

Con el auge de los LLMs, el desarrollo de ML ha integrado nuevos paradigmas centrados en la recuperación de información y el razonamiento autónomo.

*   **Embeddings y Bases de Datos Vectoriales**:
    *   *Concepto*: Representaciones numéricas densas de texto/imágenes que capturan significado semántico.
    *   *Finalidad*: Búsqueda semántica, recuperación de información para RAG (Retrieval-Augmented Generation) y sistemas de recomendación modernos.
*   **RAG (Retrieval-Augmented Generation)**:
    *   *Finalidad*: Mitigar alucinaciones de los LLMs proporcionándoles contexto factual extraído de una base de conocimiento (Vector DB) en tiempo real.
*   **Sistemas Multi-Agente (Orquestación)**:
    *   *Finalidad*: Dividir tareas complejas en agentes especializados (ej. un agente investigador, un agente programador, un agente revisor). Utilizan grafos de estados (LangGraph) para memoria y control de flujo.
*   **Ingeniería de Prompts y Structured Outputs**:
    *   *Finalidad*: Guiar el comportamiento del modelo y forzar salidas estructuradas (JSON/Pydantic) para integrarlo en pipelines de software tradicional.

---

## 📊 7. Guía de Selección de Métricas de Evaluación

La elección de la métrica debe estar alineada con el objetivo de negocio.

### Clasificación
*   **Accuracy (Exactitud)**: Útil solo si las clases están perfectamente balanceadas.
*   **Precision (Precisión)**: Minimiza falsos positivos. *(Ej: Clasificar una transacción legítima como fraude molesta al usuario).*
*   **Recall (Sensibilidad)**: Minimiza falsos negativos. *(Ej: Dejar pasar un caso de cáncer sin detectar es fatal).*
*   **F1-Score**: Media armónica de Precision y Recall. Ideal para conjuntos de datos con desbalance de clases moderado.
*   **ROC-AUC**: Capacidad del modelo para distinguir entre clases independientemente del umbral de decisión.

### Regresión
*   **MAE (Mean Absolute Error)**: Promedio de los errores absolutos. Es fácil de interpretar (mismas unidades que la salida) y robusto a outliers.
*   **MSE (Mean Squared Error)**: Penaliza fuertemente los errores grandes al elevarlos al cuadrado.
*   **RMSE (Root Mean Squared Error)**: Raíz de MSE. Vuelve a las unidades originales de salida pero mantiene la penalización a grandes errores.
*   **R² (Coeficiente de Determinación)**: Proporción de la varianza explicada por el modelo (de 0 a 1).

### Clustering
*   **Silhouette Coefficient (Coeficiente de Silueta)**: Mide la cohesión interna del clúster y la separación con otros clústeres. Rango de -1 a 1 (1 es ideal).

### IA Generativa y LLMs
*   **LLM-as-a-judge**: Utilizar un modelo superior (ej. GPT-4, Claude 3.5 Sonnet) con un prompt de evaluación (rubrica) para puntuar la salida de otro modelo basándose en criterios de exactitud, relevancia o tono.
*   **Métricas RAG (RAGAS / Trulens)**:
    *   *Context Precision*: ¿Los fragmentos recuperados son relevantes para la pregunta?
    *   *Answer Relevance*: ¿La respuesta generada responde directamente a la pregunta?
    *   *Faithfulness (Fidelidad)*: ¿La respuesta se basa estrictamente en el contexto proporcionado (evitando alucinaciones)?
*   **Perplejidad (Perplexity)**: Métrica clásica para medir qué tan bien un modelo predice la siguiente palabra (valores más bajos son mejores). Útil en el pre-entrenamiento o fine-tuning.
