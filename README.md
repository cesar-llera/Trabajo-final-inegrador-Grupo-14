# Proyecto Final Integrador — Predicción de insatisfacción de pasajeros

## Descripción del proyecto
Este proyecto fue desarrollado en el marco de la **Diplomatura en Ciencia de Datos y Análisis Avanzado**.

El objetivo es **predecir la probabilidad de insatisfacción de pasajeros de aerolíneas** a partir de variables de experiencia y contexto registradas en encuestas de satisfacción. Además, se busca identificar qué variables tienen mayor peso en la predicción para aportar información útil a la toma de decisiones de negocio.

El trabajo compara:
- un **modelo global**
- y **modelos segmentados por clase** (**Economy** vs **Business**)

La conclusión final del proyecto recomienda como solución principal un **modelo global basado en Gradient Boosting**, por ofrecer el mejor equilibrio entre desempeño predictivo y simplicidad operativa.

---

## Objetivo
Entrenar y evaluar modelos de clasificación capaces de predecir la categoría:

- `neutral or dissatisfied`
- `satisfied`

a partir de variables de experiencia del pasajero, con foco en:
- identificar riesgo de insatisfacción,
- comparar distintos algoritmos,
- analizar si la segmentación mejora el desempeño,
- interpretar qué variables son más relevantes.

---

## Dataset
Se utilizó el dataset público de Kaggle:

**Passenger Satisfaction**  
https://www.kaggle.com/datasets/johndddddd/customer-satisfaction

### Archivo esperado por el notebook
El notebook espera un archivo Excel llamado:

`satisfaction.xlsx`

con una hoja llamada:

`satisfaction_v2`

> Si el dataset no se incluye en este repositorio, debe descargarse manualmente desde Kaggle y colocarse en la misma carpeta que el notebook antes de ejecutar el proyecto.

---

## Archivos principales del repositorio
- `Trabajo_final_integrador_Grupo_14.ipynb`: notebook principal con limpieza de datos, EDA, modelado, evaluación e interpretabilidad.
- `Informe_final_Grupo_14.pdf`: informe final del proyecto.
- `README.md`: guía general del repositorio.

---

## Tecnologías y librerías utilizadas
El proyecto fue desarrollado en Python y utiliza principalmente:

- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `openpyxl`

---

## Cómo ejecutar el proyecto

### Opción 1 — Google Colab
1. Abrir el archivo `Trabajo_final_integrador_Grupo_14.ipynb` en Google Colab.
2. Subir el archivo `satisfaction.xlsx` al entorno de ejecución.
3. Ejecutar las celdas en orden, de arriba hacia abajo.

### Opción 2 — Entorno local
1. Instalar las dependencias necesarias:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn openpyxl
   ```
2. Colocar el archivo `satisfaction.xlsx` en la misma carpeta que el notebook.
3. Abrir el notebook con Jupyter:
   ```bash
   jupyter notebook
   ```
4. Ejecutar las celdas en orden.

---

## Flujo general del notebook
El notebook sigue estas etapas:

1. **Carga del dataset**
2. **Limpieza de datos**
   - recodificación de `0` como `NaN` en variables de experiencia
   - tratamiento de valores faltantes
3. **Creación del target binario**
   - `y_insat = 1` para `neutral or dissatisfied`
4. **EDA**
   - distribución de clases
   - análisis por segmento (Economy vs Business)
   - comparación de drivers de satisfacción
5. **Preprocesamiento**
   - imputación
   - one-hot encoding
   - estandarización en modelos lineales
6. **Modelado**
   - Regresión Logística
   - Random Forest
   - Gradient Boosting
7. **Evaluación**
   - ROC-AUC
   - Recall
   - Precisión
   - F1-score
   - Matriz de confusión
8. **Interpretabilidad**
   - Permutation Importance
9. **Comparación**
   - modelo global vs segmentado
   - comparación entre algoritmos

---

## Resultados principales
Los resultados mostraron que:

- la segmentación por clase se justifica analíticamente en el EDA,
- pero no mejora de forma consistente el desempeño cuando se usan modelos no lineales,
- el mejor modelo final fue **Gradient Boosting global**.

### Métricas destacadas del modelo final
- **ROC-AUC ≈ 0.994**
- **F1 ≈ 0.953**
- **Recall ≈ 0.962**

Esto sugiere una alta capacidad para identificar pasajeros con riesgo de insatisfacción.

---

## Consideraciones importantes
- El enfoque del proyecto es **post-encuesta**: el modelo utiliza respuestas ya registradas.
- El análisis muestra **relaciones predictivas**, no causalidad.
- El dataset es público y anonimizado.
- En un escenario real, la implementación requeriría monitoreo, validación temporal y definición de umbrales operativos.

---

## Autores
- Matías Nicolás Miglioranza
- César Ricardo Llera
- Mariana Beatriz Elena
- Agustina Pilar Sanchez
- Laura Rowley

---

## Contexto académico
Proyecto realizado para la **Diplomatura en Ciencia de Datos y Análisis Avanzado**.
