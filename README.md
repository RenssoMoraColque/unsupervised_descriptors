# Práctica de Reconocimiento de Actividades Humanas
![Ejemplo de acciones del dataset KTH](https://www.csc.kth.se/cvap/actions/actions.gif)


## 📌 Descripción

En esta práctica trabajaremos con la base de datos [KTH Human Activity Dataset](https://www.csc.kth.se/cvap/actions/) para realizar un sistema de reconocimiento de actividades humanas en video. El objetivo es identificar, a partir de un video, la acción realizada por una persona.

Los estudiantes deberán explorar distintas estrategias de extracción de características como:

- Filtros de Gabor
- Optical Flow (flujo óptico)
- Descriptores de puntos clave (SIFT, SURF, ORB, etc.)
- Detección de esquinas (Harris, Shi-Tomasi)
- Combinaciones de las anteriores

Cada grupo deberá decidir qué enfoque o combinación utilizar para maximizar el rendimiento del modelo de clasificación.

## 📌 Dataset

El conjunto de datos puede descargarse desde el siguiente enlace:  
[KTH Human Activity Dataset](https://www.csc.kth.se/cvap/actions/)

Este dataset contiene videos de 6 actividades humanas realizadas por 25 personas en diferentes escenarios:

- walking
- jogging
- running
- boxing
- handwaving
- handclapping

## 📌 Instrucciones

1. Formar grupos de hasta 5 personas.
2. En una primera iteración, construir un modelo que clasifique solo entre: `walking`, `running`, `boxing`, y `handclapping`.
3. En una segunda iteración, ampliar el modelo para clasificar las 6 clases completas.
4. Mostrar los resultados de ambos modelos usando:
   - Matriz de confusión
   - F1-score (macro y weighted)
   - Curva ROC (por clase, usando one-vs-rest)
   - Curva Precision-Recall
5. Subir el contenido del trabajo en:
   - Canvas del curso
   - Carpeta compartida del curso (Google Drive)
   - Repositorio en GitHub Classroom

## 📌 Evaluación

- **15 puntos** si el código funciona correctamente y se presentan todas las métricas solicitadas.
  - Los grupos deberan hacer una presentación tanto del código como del algoritmo en diapositivas. Es una presentación formal!. Evite correr código durante la presentación.    
- **5 puntos adicionales** se asignarán a los grupos con mejores resultados según una puntuación balanceada:

### 📌 Métrica de balance para ranking

```python
balanced_score = (f1_macro + f1_weighted + average_auc + average_precision) / 4
```

## 📌 Git

Si no esta muy acostumbrado a usar git, en el archivo [Instrucciones](instrucciones.md) encontrará una guia de uso.
