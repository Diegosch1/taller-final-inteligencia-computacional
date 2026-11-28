# Punto 2: máquinas de vectores de soporte (SVM)

Clasificación del Lemon Quality Dataset (Kaggle) en tres clases: limón de buena calidad, limón de mala calidad y fondo vacío. De cada imagen se extraen características de color, textura y forma, y con ellas se entrenan cinco SVM con distintos kernels e hiperparámetros. La partición es 70 % para entrenamiento y 30 % para prueba, con la semilla 6898.

## Contenido

| Archivo | Contenido |
|---|---|
| `forero_rodriguez_torres_svm.ipynb` | Notebook ejecutado con todas sus salidas: análisis exploratorio, extracción de características, los 5 experimentos, matrices de confusión, validación cruzada y análisis |
| `modelos/forero_rodriguez_torres_svm_exp1.joblib` … `exp5.joblib` | Los 5 modelos entrenados, uno por experimento |
| `resultados/estadisticas_descriptivas.csv` | Estadísticas descriptivas de los 100 atributos extraídos, exportadas por el notebook |

## Cómo ejecutarlo

1. Abrir el notebook en Google Colab.
2. Ejecutar todas las celdas. El dataset se descarga solo con `kagglehub`; no hace falta una cuenta de Kaggle.

## Cómo cargar un modelo entrenado

```python
import joblib
modelo = joblib.load("modelos/forero_rodriguez_torres_svm_exp1.joblib")
```

**Nota sobre los nombres:** el notebook se ejecutó con `APELLIDOS = "torres_castellanos"`. Por eso sus salidas mencionan ese prefijo. Los modelos se renombraron después al formato del grupo (`forero_rodriguez_torres`), pero su contenido es el mismo.

Para que la última sección del notebook cargue estos modelos:

1. En la celda de configuración, cambiar el valor a `APELLIDOS = "forero_rodriguez_torres"`.
2. Copiar la carpeta `modelos/` dentro de `resultados_forero_rodriguez_torres_svm/`.
