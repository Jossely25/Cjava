# Introduction to Neural Networks 🧠

Repositorio que contiene un notebook desarrollado en Google Colab/Jupyter para introducir los conceptos fundamentales de las Redes Neuronales Artificiales utilizando Python y TensorFlow.

El proyecto presenta paso a paso el proceso de construcción, entrenamiento y evaluación de un modelo de aprendizaje profundo aplicado a un problema de clasificación de imágenes.

---

# Objetivo

Comprender los fundamentos del Deep Learning mediante el desarrollo de una red neuronal capaz de clasificar imágenes pertenecientes a diferentes categorías de prendas de vestir.

Durante el desarrollo del notebook se abordan conceptos como:

- Redes neuronales artificiales.
- Aprendizaje supervisado.
- Entrenamiento de modelos.
- Evaluación del rendimiento.
- Predicción utilizando datos no vistos.

---

# Características

- Notebook interactivo.
- Desarrollo paso a paso.
- Ejemplos prácticos.
- Clasificación de imágenes.
- Implementación utilizando TensorFlow/Keras.
- Explicación de conceptos básicos de Deep Learning.

---

# Tecnologías utilizadas

- Python 3
- Jupyter Notebook
- Google Colab
- TensorFlow
- Keras
- NumPy
- Matplotlib

---

# Estructura del proyecto

```text
neural-networks-introduction/
│
├── Sesion_01.ipynb
└── README.md
```

---

# Contenido del notebook

El notebook desarrolla las siguientes etapas:

## 1. Introducción a las Redes Neuronales

Se presentan los conceptos básicos del funcionamiento de una red neuronal artificial y su aplicación en problemas de clasificación.

---

## 2. Preparación del conjunto de datos

Se carga el conjunto de datos y se prepara para ser utilizado durante el entrenamiento del modelo.

Las actividades incluyen:

- Carga del dataset.
- Normalización de datos.
- División entre entrenamiento y prueba.

---

## 3. Construcción del modelo

Se crea una red neuronal secuencial utilizando TensorFlow/Keras.

Entre los componentes utilizados se encuentran:

- Capas densas (*Dense Layers*).
- Funciones de activación.
- Capa de salida para clasificación.

---

## 4. Entrenamiento

El modelo aprende a partir de los datos mediante un proceso iterativo de entrenamiento.

Durante esta etapa se ajustan automáticamente los pesos de la red neuronal.

---

## 5. Evaluación

Se analiza el desempeño del modelo utilizando datos que no participaron en el entrenamiento.

Se calculan métricas como:

- Precisión (Accuracy).
- Pérdida (Loss).

---

## 6. Predicción

Finalmente se realizan predicciones sobre nuevas imágenes para comprobar la capacidad del modelo de generalizar.

---

# Requisitos

Antes de ejecutar el notebook es necesario contar con:

- Python 3.10 o superior.
- Jupyter Notebook o Google Colab.

---

# Instalación

Clonar el repositorio:

```bash
git clone https://github.com/USUARIO/neural-networks-introduction.git
```

Instalar las dependencias:

```bash
pip install tensorflow numpy matplotlib notebook
```

---

# Ejecución

Iniciar Jupyter Notebook:

```bash
jupyter notebook
```

Abrir:

```text
Sesion_01.ipynb
```

También puede ejecutarse directamente desde **Google Colab**.

---

# Flujo de trabajo

```text
Carga del Dataset
        │
        ▼
Preprocesamiento
        │
        ▼
Construcción del Modelo
        │
        ▼
Entrenamiento
        │
        ▼
Evaluación
        │
        ▼
Predicción
```

---

# Competencias desarrolladas

Durante el desarrollo del notebook se aplican conocimientos relacionados con:

- Inteligencia Artificial.
- Deep Learning.
- Redes Neuronales Artificiales.
- Clasificación de imágenes.
- Ciencia de Datos.
- TensorFlow y Keras.
- Procesamiento de datos.

---

# Capturas

Puedes agregar imágenes como:

```text
docs/modelo.png

docs/accuracy.png

docs/predicciones.png

docs/loss.png
```

---

# Autor

**Jossely Elena Aguirre Acuña**

---

# Licencia

Proyecto desarrollado con fines académicos para el aprendizaje de Redes Neuronales Artificiales y técnicas de clasificación mediante Deep Learning utilizando TensorFlow y Keras.
