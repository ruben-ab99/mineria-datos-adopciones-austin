# Predicción de Adopciones de Animales en Refugios (Austin Animal Center)

Proyecto académico de la asignatura **Minería de Datos** (Grado en Ingeniería Informática, Universidad de Castilla-La Mancha — UCLM, curso 2026).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ruben-ab99/mineria-datos-adopciones-austin/blob/main/notebooks/Proyecto_Mineria_Adopciones.ipynb)

## Autores
* Rubén Alaminos Borrallo
* Daniel Sánchez Estirado
* Marcos Hurtado Morcillo
* Sara de la Hoz Escuderos

## 1. Descripción del problema y objetivo
La saturación en los centros de acogida reduce los recursos disponibles y aumenta el riesgo de estancias prolongadas o eutanasia. Este proyecto aplica de forma completa la metodología **KDD** (*Knowledge Discovery in Databases*) para evaluar si las características disponibles **el mismo día del ingreso** de un perro o un gato permiten predecir si su resolución final será una adopción (`Adoptado = 1`) frente a otro desenlace (`Adoptado = 0`).

El componente de inteligencia reside en la **detección temprana** de animales con baja probabilidad de adopción para priorizar intervenciones veterinarias o conductuales desde el momento de la admisión.

## 2. Metodología KDD aplicada
1. **Selección e integración:** Filtrado exclusivo de perros y gatos sobre los conjuntos históricos *Intakes* (173.812 filas) y *Outcomes* (173.775 filas) del *Austin Animal Center* (octubre 2013 – mayo 2025). Resolución de cardinalidad N:M mediante ordenación cronológica y número de estancia (`Animal ID` + `Visita`), eliminación de duplicados exactos y control de coherencia temporal (`Salida >= Entrada`).
2. **Prevención de fuga de información (*data leakage*):** Exclusión de todas las variables de salida y demostración empírica de fuga retroactiva en `Name_Intake` (coincidencia del 100% con `Name_Outcome` y tasa de adopción del 71,92% en nombres con `*` asignados durante la estancia).
3. **Preprocesamiento y transformación:** Conversión de edad a días continuos (`Edad_Dias`), descomposición de sexo y estado reproductivo, consolidación clínica de `Intake Condition` (20 → 6 categorías), reducción de cardinalidad de razas y colores, y agregaciones históricas libres de fuga (`Num_Visitas_Previas`, `Ingresos_Refugio_7d`). Dataset depurado: **162.199 filas × 19 columnas, 0 valores nulos**.
4. **Modelización y evaluación temporal:** Ante la deriva temporal (*concept drift*) observada a partir de 2020, se aplicó partición temporal estricta: entrenamiento **2013–2021** (n = 126.594; 47,88% adopciones) y prueba futura **2022–2025** (n = 35.605; 61,55% adopciones), encapsulando `StandardScaler` y `OneHotEncoder` en un `Pipeline` de `scikit-learn`.

## 3. Resumen de resultados (Test temporal 2022–2025)

| Modelo | CV ROC-AUC (Train) | Accuracy | Precision (1) | Recall (1) | Recall (0 - No Adopt.) | F1 (1) | ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline (`DummyClassifier`) | 0.5000 ± 0.0000 | 0.3845 | 0.0000 | 0.0000 | 1.0000 | 0.0000 | 0.5000 | 0.6155 |
| Regresión Logística | 0.7107 ± 0.0029 | 0.6991 | 0.7411 | 0.7856 | 0.5606 | 0.7627 | 0.7230 | 0.7725 |
| Árbol de Decisión (`max_depth=8`) | 0.7497 ± 0.0024 | 0.6682 | 0.7622 | 0.6699 | 0.6654 | 0.7131 | 0.7446 | 0.7958 |
| **Random Forest** | **0.7591 ± 0.0009** | **0.7043** | **0.7817** | **0.7209** | **0.6777** | **0.7501** | **0.7646** | **0.8199** |

* **Variables con mayor importancia predictiva (permutación en ROC-AUC):** `Edad_Dias` (0,0840), `Intake Type` (0,0631), `Condicion_Agrupada` (0,0532) y `Estado_Reproductivo` (0,0262).
* **Análisis diferencial Perros vs. Gatos (Random Forest):** Mayor capacidad discriminativa en gatos (**ROC-AUC = 0,7975**, *Recall* No Adoptados = 76,75%, dominado por `Edad_Dias`) que en perros (**ROC-AUC = 0,7261**, *Recall* No Adoptados = 59,85%, dominado por `Intake Type`).
* **Control de sobreajuste (*overfitting*):** Un Árbol de Decisión sin podar pasa de AUC 0,9999 en entrenamiento a 0,6094 en prueba; al podarlo (`max_depth=8`, `min_samples_leaf=50`) mejora a 0,7446 en prueba.
* **Auditoría de reincidentes:** Excluir los 1.048 registros en Test con animales vistos en Train (2,94%) mantiene el rendimiento intacto (*Accuracy* = 0,7051; ROC-AUC = 0,7655).

## 4. Estructura del repositorio
* `notebooks/Proyecto_Mineria_Adopciones.ipynb`: Cuaderno completo de Google Colab con todo el proceso KDD.
* `data/README.md`: Procedencia, licencia e instrucciones para descargar los conjuntos de datos originales.
* `figures/`: Gráficos de análisis exploratorio, evaluación de modelos e importancia de variables.
* `reports/`: Informes académicos en formato ACM (Entrega 1, Entrega 2 e Informe Final).
* `presentation/`: Diapositivas de la exposición en clase.
* `requirements.txt`: Dependencias de Python necesarias para ejecutar el código.

## 5. Instrucciones de ejecución
1. Descargue los dos archivos CSV siguiendo las instrucciones en `data/README.md`.
2. Suba los archivos a una carpeta de Google Drive llamada `Mineria_Datos_Proyecto` (o ajuste la variable `ruta_carpeta` en el cuaderno).
3. Abra `notebooks/Proyecto_Mineria_Adopciones.ipynb` mediante el botón **Open in Colab** superior y ejecute las celdas en orden secuencial.
