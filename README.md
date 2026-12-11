# Taller de Aprendizaje No Supervisado: Clustering y PCA

Este repositorio contiene una serie de ejercicios prácticos y notebooks enfocados en técnicas de **Aprendizaje No Supervisado**, abordando tanto la **reducción de dimensionalidad** (PCA, t-SNE) como algoritmos de **agrupamiento (clustering)** (K-Means, Jerárquico/Aglomerativo, GMM, DBSCAN) y **detección de anomalías** (Isolation Forest).

El proyecto se divide en dos casos de estudio principales: uno basado en **variables categóricas** (clasificación de setas) y otro basado en **variables numéricas** (segmentación de clientes de tarjetas de crédito).

---

## 📁 Estructura del Repositorio

```text
├── datasets/
│   ├── .gitkeep
│   ├── CC GENERAL.csv                       # Dataset numérico de clientes de tarjetas de crédito
│   └── mushrooms.csv                        # Dataset categórico de clasificación de setas
├── .gitignore                               # Archivos y carpetas ignorados por Git (ej. .venv)
├── Clustering-Mushrooms_notebook_DR.ipynb   # Análisis completo y avanzado sobre el dataset de setas
├── Clustering-PCA_DR.ipynb                  # Introducción básica a PCA y K-Means con setas
├── Clustering-PCA_extendido_DR.ipynb        # Plantilla/versión extendida del taller de setas
├── Clustering-creditcard_extendid_DR.ipynb  # Análisis completo de segmentación de tarjetas de crédito
├── Clustering-creditcard_notebook_DR.ipynb  # Segmentación de tarjetas + Ingeniería de KPIs y Log-transform
├── LICENSE                                  # Licencia MIT del proyecto
├── README.md                                # Documentación principal del repositorio
└── requirements.txt                         # Dependencias y librerías necesarias
```

---

## 📓 Descripción de los Notebooks

### Parte 1: Dataset de Setas (`mushrooms.csv`) — Variables Categóricas
En este bloque se utiliza la etiqueta real (`class`: comestible o venenosa) únicamente para validar qué tan bien logran los algoritmos no supervisados descubrir la estructura oculta de los datos.

* **`Clustering-PCA_DR.ipynb`**: 
  Notebook introductorio. Realiza la limpieza básica (eliminación de variables constantes y codificación *One-Hot*), aplica **PCA** para visualizar los datos en 2D y evaluar cuántas componentes necesita un *Random Forest* para mantener su precisión, y finaliza con una segmentación básica usando **K-Means**.
* **`Clustering-Mushrooms_notebook_DR.ipynb`**: 
  Versión completa y resuelta del caso de las setas. Además de PCA y K-Means, incorpora visualización no lineal con **t-SNE**, compara múltiples algoritmos (**Aglomerativo, GMM y DBSCAN** usando distancias Euclídea y Jaccard), evalúa con métricas externas (**ARI, NMI**) e internas (**Silhouette**), genera un **dendrograma** y detecta muestras atípicas con **Isolation Forest**.
* **`Clustering-PCA_extendido_DR.ipynb`**: 
  Versión guiada (estructura base con ejercicios planteados) correspondiente al taller ampliado del dataset de setas.

### Parte 2: Dataset de Tarjetas de Crédito (`CC GENERAL.csv`) — Variables Numéricas
Un caso real de aprendizaje no supervisado **sin etiquetas**, donde el objetivo es segmentar a ~9.000 clientes según su comportamiento financiero para definir estrategias de marketing y riesgo.

* **`Clustering-creditcard_extendid_DR.ipynb`**: 
  Aborda el flujo estándar para datos numéricos: imputación de nulos con la mediana, estandarización (`StandardScaler`), reducción con **PCA**, selección del número óptimo de clusters mediante el **Método del Codo y Silhouette**, comparativa de algoritmos (**K-Means, Aglomerativo, GMM, DBSCAN**), visualización con **t-SNE**, interpretación de perfiles mediante mapas de calor (*heatmaps*) y detección de fraudes/anomalías con **Isolation Forest**.
* **`Clustering-creditcard_notebook_DR.ipynb`**: 
  Incluye todo el análisis del notebook anterior y añade una sección avanzada de **Ingeniería de Características (KPIs)** (como el *ratio de uso del límite de crédito* y la *compra media por transacción*) junto con **transformaciones logarítmicas** para corregir el sesgo financiero, logrando identificar dos grandes segmentos de negocio accionables (*Buscadores de liquidez/riesgo* vs. *Compradores activos*).

---

## 🚀 Instalación y Uso

1. **Clonar el repositorio:**
   ```bash
   git clone <url-de-tu-repositorio>
   cd <nombre-del-repositorio>
   ```

2. **Crear un entorno virtual e instalar dependencias:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # En Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Ejecutar los notebooks:**
   Abre el proyecto en **VS Code** o **Jupyter Notebook/Lab**, selecciona el kernel asociado a tu entorno `.venv` y ejecuta las celdas secuencialmente.

---

## 📄 Licencia
Este proyecto está bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.