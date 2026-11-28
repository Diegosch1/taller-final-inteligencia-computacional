# Punto 4: redes neuronales convolucionales (CNN)

Clasificación de las imágenes del Lemon Quality Dataset (Kaggle) en tres clases: limón de buena calidad, limón de mala calidad y fondo vacío. Se comparan un baseline MLP y tres CNN de complejidad creciente. También se entrenan variantes de la CNN 2, con y sin cada técnica, para medir su impacto: Batch Normalization, Data Augmentation y Dropout.

## Contenido

| Archivo | Contenido |
|---|---|
| `forero_rodriguez_torres_cnn.ipynb` | Notebook ejecutado con GPU, con todas sus salidas: análisis del dataset, entrenamiento, curvas, matrices de confusión, ejemplos mal clasificados y tabla de resultados |
| `modelos/forero_rodriguez_torres_baseline.h5` | Baseline MLP |
| `modelos/forero_rodriguez_torres_cnn1.h5`, `cnn2.h5`, `cnn3.h5` | Las tres CNN |
| `modelos/forero_rodriguez_torres_cnn2_sin_bn.h5`, `cnn2_sin_aumento.h5`, `cnn2_sin_dropout.h5`, `cnn2_dropout_05.h5` | Variantes de la CNN 2 para medir el impacto de cada técnica |

## Cómo ejecutarlo

1. Abrir el notebook en Google Colab con acelerador GPU (Entorno de ejecución → Cambiar tipo de entorno de ejecución).
2. Ejecutar todas las celdas. El dataset se descarga solo con `kagglehub`; no hace falta una cuenta de Kaggle.

## Cómo cargar un modelo entrenado

```python
from tensorflow import keras
modelo = keras.models.load_model("modelos/forero_rodriguez_torres_cnn2.h5")
```

**Nota sobre los nombres:** el notebook se ejecutó con `APELLIDOS = "torres_castellanos"`. Por eso sus salidas mencionan ese prefijo. Los modelos se renombraron después al formato del grupo (`forero_rodriguez_torres`), pero su contenido es el mismo.

Para que el notebook use estos modelos:

1. En la celda de configuración, cambiar el valor a `APELLIDOS = "forero_rodriguez_torres"`.
2. Copiar la carpeta `modelos/` dentro de `resultados_forero_rodriguez_torres_cnn/`.
