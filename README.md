# Análisis de Reviews de Productos de Amazon (NLP + Sentiment Analysis)

![amazon-reviews](https://www.revuze.it/blog/wp-content/uploads/sites/2/2020/03/Amazon-Review-Analysis.png)

## Descripción

Proyecto de **Análisis Exploratorio de Datos (EDA)** y **Análisis de Sentimiento (NLP)** aplicado a **40.000 reviews de productos de Amazon**.  
Se comparan enfoques de sentimiento usando **NLTK (VADER)** y **TextBlob**, generando nuevas variables de sentimiento y contrastándolas con la puntuación real (**Score**, 1 a 5) para evaluar coherencia entre texto y calificación.

## Objetivos

A partir del dataset de reviews:

1. Importar los datos en un `pandas.DataFrame` usando `read_csv()`.
2. Realizar un **EDA** (estructura, tipos de datos, valores nulos, distribución general).
3. Aplicar **limpieza** (cuando sea necesario).
4. Ejecutar **análisis de sentimiento** utilizando las columnas:
   - **Summary** (resumen)
   - **Text** (contenido de la review)
5. Crear columnas nuevas con el sentimiento calculado por:
   - **NLTK / VADER**
   - **TextBlob**
6. Comparar el sentimiento obtenido vs **Score** (1–5).
7. Graficar resultados.
8. Obtener el **Top 10** de productos mejor valorados y el **Top 10** peor valorados (según `Score` y/o sentimiento).
9. Graficar resultados.

## Dataset

- **Fuente (CSV):** `Reviews_40000.csv`  
- **Link:** https://raw.githubusercontent.com/raimonizard/datasets/refs/heads/main/Reviews_40000.csv  
- **Tamaño:** ~40.000 filas (en el notebook se cargan **39.999** registros)

### Columnas principales

- `Id`: identificador de la review  
- `ProductId`: identificador del producto  
- `UserId`: identificador del usuario  
- `ProfileName`: nombre del perfil (puede tener nulos)  
- `HelpfulnessNumerator`, `HelpfulnessDenominator`: votos de utilidad  
- `Score`: calificación numérica (1 a 5)  
- `Time`: timestamp  
- `Summary`: resumen del comentario (puede tener nulos)  
- `Text`: texto completo del comentario  

## Metodología (resumen)

### 1) Importación y librerías
- Carga de datos desde GitHub (raw CSV).
- Descarga de recursos NLTK necesarios (tokenizers / lexicon VADER, etc.).

### 2) EDA (Exploración)
- Vista inicial (`head`, `tail`)
- `info()` y tipos de datos (`dtypes`)
- Conteo y porcentaje de nulos
- Visualización del comportamiento de columnas y exploración de actividad:
  - Top usuarios con más reviews
  - Top productos con más reviews

### 3) Análisis de sentimiento
- **VADER (NLTK)** para puntajes de sentimiento.
- **TextBlob** para polaridad / subjetividad.
- Creación de columnas adicionales con los resultados de sentimiento.
- Comparación de sentimiento vs `Score` (1–5).

### 4) Ranking de productos
- Cálculo y visualización del **Top 10** mejor y peor valorados.

## Tecnologías y librerías

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from nltk.sentiment import SentimentIntensityAnalyzer
from tqdm.notebook import tqdm
from textblob import TextBlob
import nltk
```

- **pandas**: manipulación de datos
- **matplotlib / seaborn**: visualización
- **NLTK (VADER)**: análisis de sentimiento basado en lexicón
- **TextBlob**: análisis de polaridad y subjetividad
- **tqdm**: barras de progreso en procesos iterativos

## Cómo usar

### Opción 1: Google Colab (recomendado)

Abre el notebook directamente en Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/williamG7/Analisis-Reviews-Amazon/blob/main/Analisis_reviews_productos_Amazon_GuzmanWilliam.ipynb)

### Opción 2: Ejecución local

1. Clonar el repositorio
```bash
git clone https://github.com/williamG7/Analisis-Reviews-Amazon.git
cd Analisis-Reviews-Amazon
```

2. Instalar dependencias
```bash
pip install pandas matplotlib seaborn nltk textblob tqdm
```

3. Ejecutar el notebook
```bash
jupyter notebook Analisis_reviews_productos_Amazon_GuzmanWilliam.ipynb
```

> Nota: el notebook descarga recursos de NLTK automáticamente con `nltk.download(...)`.

## Estructura del repositorio

```
Analisis-Reviews-Amazon/
│
├── Analisis_reviews_productos_Amazon_GuzmanWilliam.ipynb   # Notebook principal
└── README.md                                               # Documentación del proyecto
```

## Autor

**William Guzmán**  
GitHub: https://github.com/williamG7

## Licencia

Proyecto con fines educativos y de aprendizaje. Si lo reutilizas, agradezco que lo cites o menciones el repositorio.

---

Si este proyecto te sirvió, considera darle una ⭐ en GitHub.
