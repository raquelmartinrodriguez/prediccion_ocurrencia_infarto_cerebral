# Análisis de los factores asociados al ictus en población adulta y desarrollo de un modelo predictivo basado en regresión logística.

**Trabajo Fin de Máster (TFM)**

Análisis de factores asociados al ictus registrado y evaluación del rendimiento predictivo de dos modelos de regresión logística.

**Autora:** Raquel Martín Rodríguez

---

## 1. Descripción del proyecto

Este proyecto desarrolla un análisis estadístico y predictivo de un conjunto de datos sobre ictus (*stroke*), con el objetivo de estudiar las características clínicas, demográficas y sociodemográficas asociadas a la presencia de ictus registrado en población adulta.

El trabajo utiliza técnicas de análisis exploratorio de datos, estadística descriptiva, contrastes de hipótesis y aprendizaje automático supervisado para evaluar la capacidad de dos modelos de regresión logística para distinguir entre registros con y sin ictus.

Se presta especial atención a tres aspectos metodológicos:

- El desequilibrio existente entre las clases de la variable objetivo.
- El tratamiento de los valores ausentes del índice de masa corporal (IMC).
- La evaluación del rendimiento mediante métricas complementarias y diferentes umbrales de clasificación.

El proyecto tiene un carácter académico y exploratorio. No constituye una herramienta de diagnóstico ni permite estimar el riesgo futuro individual de sufrir un ictus.

## 2. Objetivos

### Objetivo general

Evaluar la capacidad de las características clínicas y sociodemográficas disponibles para distinguir entre personas adultas con y sin ictus registrado, mediante la comparación de dos modelos de regresión logística.

### Objetivos específicos

- Describir las características demográficas, clínicas y de estilo de vida de la población adulta analizada.
- Identificar diferencias y asociaciones entre las variables disponibles y la presencia de ictus registrado.
- Explorar las relaciones entre edad, glucosa media e índice de masa corporal.
- Evaluar si la incorporación de variables sociodemográficas y de tabaquismo mejora el rendimiento de un modelo basado en variables clínicas.
- Analizar el compromiso entre sensibilidad, especificidad y falsos positivos mediante distintos umbrales de clasificación.
- Examinar las limitaciones metodológicas y el alcance de los resultados obtenidos.

## 3. Conjunto de datos

El análisis se realiza a partir del archivo `stroke.csv`, compuesto inicialmente por:

- **5.110 registros**
- **12 variables**

El conjunto de datos contiene información demográfica, clínica y relacionada con el estilo de vida, así como una variable binaria que indica la presencia o ausencia de ictus registrado.

### Selección de la población

Se establecieron los siguientes criterios:

- Inclusión de participantes de 18 años o más.
- Exclusión de los registros correspondientes a menores de edad.
- Exclusión de un único registro perteneciente a la categoría `Other` de la variable `gender`, debido a su representación insuficiente para el análisis separado de dicha categoría.

La muestra final quedó constituida por **4.253 participantes adultos**, de los cuales 247 presentaban ictus registrado (5,81 %).

### Variables analizadas

| Variable | Descripción |
|---|---|
| `age` | Edad |
| `gender` | Género registrado |
| `hypertension` | Presencia de hipertensión |
| `heart_disease` | Presencia de enfermedad cardíaca |
| `ever_married` | Haber estado casado alguna vez |
| `work_type` | Tipo de actividad laboral |
| `Residence_type` | Tipo de residencia |
| `avg_glucose_level` | Nivel medio de glucosa |
| `bmi` | Índice de masa corporal |
| `smoking_status` | Situación respecto al tabaquismo |
| `stroke` | Variable objetivo: presencia o ausencia de ictus |
| `id` | Identificador del registro |

## 4. Metodología

El análisis se organiza en las siguientes etapas:

### 4.1. Análisis exploratorio de datos (EDA)

- Inspección de la estructura y dimensiones del conjunto de datos.
- Identificación de tipos de variables, categorías y valores ausentes.
- Comprobación de registros duplicados.
- Análisis descriptivo univariante y bivariante.
- Representación gráfica de las distribuciones.
- Estudio de la distribución de la variable objetivo.

### 4.2. Análisis estadístico

Se aplicaron diferentes contrastes de hipótesis según la naturaleza de las variables:

- Prueba de independencia chi-cuadrado.
- Prueba exacta de Fisher.
- Prueba U de Mann-Whitney.
- Correlación de Spearman.

Se utilizó un nivel de significación de 0,05.

### 4.3. Preparación de los datos

- Selección de la población adulta.
- Eliminación de variables identificativas no relevantes para la modelización.
- División estratificada en conjuntos de entrenamiento (80 %) y prueba (20 %).
- Imputación de los valores ausentes del IMC mediante la mediana del conjunto de entrenamiento.
- Codificación indicadora (*One-Hot Encoding*) de las variables categóricas.
- Comprobación de la correspondencia de las columnas entre ambos conjuntos.

Se utilizó una semilla aleatoria fija (`random_state=42`) para facilitar la reproducibilidad.

### 4.4. Modelización

Se desarrollaron dos modelos de regresión logística:

**Modelo 1. Modelo inicial**

Incluye cinco variables predictoras:

- Edad.
- Hipertensión.
- Enfermedad cardíaca.
- Glucosa media.
- Índice de masa corporal.

**Modelo 2. Modelo ampliado**

Incorpora las cinco variables anteriores y añade:

- Género.
- Haber estado casado alguna vez.
- Tipo de trabajo.
- Tipo de residencia.
- Tabaquismo.

Ambos modelos utilizan ponderación de clases (`class_weight="balanced"`) para abordar el desequilibrio de la variable objetivo.

### 4.5. Evaluación del rendimiento

Se utilizaron las siguientes métricas:

- Matriz de confusión.
- Sensibilidad (*Recall*).
- Especificidad.
- Valor predictivo positivo (VPP).
- F1-score.
- Área bajo la curva ROC (AUC-ROC).
- Precisión media (*Average Precision*).

También se realizó un análisis exploratorio de diferentes umbrales de clasificación para estudiar el equilibrio entre la detección de casos positivos y la generación de falsos positivos.

### 4.6. Perfiles hipotéticos

Finalmente, se construyeron cinco perfiles hipotéticos para ilustrar el comportamiento del modelo inicial ante diferentes combinaciones de características clínicas.

Las puntuaciones obtenidas tienen una finalidad exclusivamente ilustrativa y no deben interpretarse como probabilidades individuales calibradas de sufrir un ictus.

## 5. Resultados principales

El modelo inicial obtuvo los siguientes resultados sobre el conjunto de prueba:

| Métrica | Resultado |
|---|---:|
| AUC-ROC | 0,812 |
| Average Precision | 0,235 |
| Sensibilidad (umbral 0,50) | 69,4 % |
| Especificidad (umbral 0,50) | 75,1 % |
| Valor predictivo positivo (umbral 0,50) | 14,5 % |

Al reducir el umbral de clasificación a 0,30:

- La sensibilidad aumentó hasta el 91,8 %.
- La especificidad descendió al 58,7 %.
- El valor predictivo positivo fue del 12,0 %.

La incorporación de variables sociodemográficas y de tabaquismo en el modelo ampliado no produjo una mejora del rendimiento observado. Su AUC-ROC fue de 0,808, frente a 0,812 del modelo inicial.

Estos resultados ponen de manifiesto la importancia de evaluar los modelos mediante diferentes métricas, especialmente cuando se trabaja con conjuntos de datos desequilibrados.

## 6. Tecnologías y herramientas

El proyecto se ha desarrollado utilizando las siguientes herramientas y bibliotecas:

| Tecnología / biblioteca | Aplicación |
|---|---|
| Python | Lenguaje de programación |
| Jupyter Notebook | Desarrollo y documentación del análisis |
| pandas | Manipulación y análisis de datos |
| NumPy | Operaciones numéricas |
| Matplotlib | Visualización de datos |
| seaborn | Visualización estadística |
| SciPy | Contrastes estadísticos y correlaciones |
| scikit-learn | Preprocesamiento, regresión logística y evaluación de modelos |
| Git | Control de versiones |
| GitHub | Alojamiento y seguimiento del proyecto |

### Entorno y versiones

### Entorno de desarrollo

El proyecto se ha desarrollado utilizando Python 3.14.5 en un entorno de 64 bits, mediante Jupyter Notebooks en Visual Studio Code.

Las principales bibliotecas utilizadas han sido:

| Biblioteca | Versión | Aplicación |
|---|---:|---|
| pandas | 3.0.3 | Manipulación y análisis de datos |
| NumPy | 2.5.0 | Operaciones numéricas |
| Matplotlib | 3.11.0 | Visualización de datos |
| seaborn | 0.13.2 | Visualización estadística |
| SciPy | 1.18.1 | Pruebas estadísticas |
| scikit-learn | 1.9.1 | Construcción y evaluación de modelos predictivos |

El entorno se ha documentado mediante el archivo `requirements.txt`, que recoge las versiones de las principales dependencias del proyecto.
## 7. Estructura del repositorio

La organización del proyecto es la siguiente:

```text
proyecto/
│
├── prediccion_infarto_cerebral.ipynb
│   └── Cuaderno principal del análisis
│
├── prediccion_infarto_cerebral.html
│   └── Versión HTML del cuaderno
│
├── stroke.csv
│   └── Conjunto de datos original (si su distribución está autorizada)
│
├── requirements.txt
│   └── Dependencias y versiones del entorno
│
└── README.md
    └── Documentación del proyecto
```

## 8. Instalación y ejecución

### Requisitos previos

- Python.
- Jupyter Notebook.
- Las bibliotecas incluidas en `requirements.txt`.

### Instalación

Clonar el repositorio:

```bash
git clone URL_DEL_REPOSITORIO
```

Acceder al directorio:

```bash
cd proyecto
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Iniciar Jupyter Notebook:

```bash
jupyter notebook
```

Abrir `prediccion_infarto_cerebral.ipynb` y ejecutar las celdas en orden.

El archivo `stroke.csv` debe encontrarse en la ruta esperada por el cuaderno.

## 9. Limitaciones del estudio

Los resultados deben interpretarse teniendo en cuenta las siguientes limitaciones:

- La fuente original del conjunto de datos no dispone de documentación suficiente para evaluar su representatividad.
- El análisis se limita a registros de ictus existentes y no dispone de un periodo de seguimiento para estudiar nuevos episodios.
- La variable objetivo presenta un desequilibrio importante entre clases.
- La imputación del IMC no permite recuperar los valores reales ausentes.
- No se ha realizado validación externa.
- No se ha evaluado la calibración de las probabilidades.
- El análisis exploratorio de umbrales y la comparación de modelos utilizan el mismo conjunto de prueba.

Por tanto, el estudio tiene un alcance exploratorio y académico. Sus resultados no deben utilizarse para el diagnóstico, la predicción clínica individual ni la toma de decisiones asistenciales.

## 10. Autoría

**Raquel Martín Rodríguez**

Trabajo Fin de Máster.

Proyecto académico de análisis de datos y modelización predictiva aplicado al estudio del ictus.

---

*Este repositorio recoge el desarrollo técnico y analítico del proyecto, incluyendo el código, el procesamiento de los datos, los análisis estadísticos y la evaluación de los modelos.*
