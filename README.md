# Air Quality Analysis | Machine Learning

Proyecto académico de Ciencia de Datos e Inteligencia Artificial — Sebastián Chamorro.

## Objetivo
Explorar mediciones ambientales y desarrollar modelos de regresión para estimar concentraciones de CO y NOx a partir de mediciones de sensores y variables ambientales.

## Datos y metodología
El archivo utilizado en el notebook contiene 9.357 filas y 16 columnas. Se identificaron mediciones inválidas codificadas como -200, se sustituyeron por NaN y se realizó una imputación por mediana. Se excluyeron NMHC_GT y CO_level. El análisis incluye estadísticas descriptivas, histogramas, correlaciones, boxplots y extracción de características temporales (mes, hora y día de la semana).

El modelado utiliza una división aleatoria 80/20, StandardScaler, PCA de siete componentes y pipelines de Random Forest y Gradient Boosting.

## Resultados registrados para CO

| Modelo | MAE | RMSE | R² |
|---|---:|---:|---:|
| Random Forest | 35.6536 | 62.9697 | 0.899950 |
| Gradient Boosting | 46.6459 | 72.6134 | 0.866958 |

Son resultados exploratorios guardados en el notebook original, no resultados de una validación independiente. Para NOx se incluye entrenamiento y predicción, pero no una tabla final de métricas.

## Limitaciones y próximos pasos
- Ajustar la imputación únicamente con datos de entrenamiento para evitar fuga de información.
- Excluir observaciones con objetivos faltantes en lugar de imputar sus etiquetas.
- Verificar el formato de fechas y considerar una validación cronológica.
- Completar la evaluación de NOx y comparar modelos con y sin PCA.
- Documentar las unidades y verificar la procedencia y versión exacta del CSV.

## Ejecución
El notebook original se ejecutó en Google Colab. Abrir `notebooks/air_quality_analysis.ipynb` en Colab y cargar el archivo `AirQualityUCI.csv` utilizado en el trabajo (no incluido). La versión exacta del CSV debe contener los nombres de columnas utilizados en el notebook. El archivo original de UCI puede requerir adaptación; referencia: https://archive.ics.uci.edu/dataset/360/air+quality.

Las dependencias principales se enumeran en `requirements.txt`. No se ha reproducido el entrenamiento sin el CSV original.
