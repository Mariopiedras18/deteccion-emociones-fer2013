# Proyecto: Reconocimiento de Emociones Faciales (FER-2013)

Este proyecto entrena y evalúa modelos de reconocimiento de emociones faciales a partir de imágenes en escala de grises de `48 × 48` píxeles del dataset **FER-2013**, utilizando el notebook `Proyecto_Emociones_FER2013.ipynb`.

---

## 1. Dónde descargar el dataset

El dataset utilizado es **FER-2013**, disponible en Kaggle:

- **Enlace de descarga:** [FER-2013 en Kaggle (msambare/fer2013)](https://www.kaggle.com/datasets/msambare/fer2013)

### Pasos para descargarlo y ubicarlo

1. Entra al enlace de Kaggle e inicia sesión (requiere cuenta gratuita de Kaggle).
2. Haz clic en **Download** para bajar el archivo `.zip`.
3. Descomprime el archivo y renombra la carpeta principal a **`data_rostros`**.
4. Coloca la carpeta `data_rostros` **junto al notebook** `Proyecto_Emociones_FER2013.ipynb`, respetando esta estructura:

```text
DETECCION DE EMOCIONES/
├── Proyecto_Emociones_FER2013.ipynb
├── README.md
└── data_rostros/
    ├── train/
    │   ├── angry/
    │   ├── disgust/
    │   ├── fear/
    │   ├── happy/
    │   ├── neutral/
    │   ├── sad/
    │   └── surprise/
    └── test/
        ├── angry/
        ├── disgust/
        ├── fear/
        ├── happy/
        ├── neutral/
        ├── sad/
        └── surprise/
```

---

## 2. Requisitos e instalación

- **Python 3.10 o superior** (recomendado Python 3.12).
- Librerías necesarias:
  - `numpy`
  - `pandas`
  - `matplotlib`
  - `seaborn`
  - `opencv-python`
  - `scikit-image`
  - `scikit-learn`
  - `torch`
  - `jupyter` / `ipykernel`

### Instalación con `pip`

```bash
pip install numpy pandas matplotlib seaborn opencv-python scikit-image scikit-learn torch jupyter ipykernel
```

*(Si tienes GPU NVIDIA y deseas acelerar el entrenamiento de la CNN, instala la versión de PyTorch con CUDA siguiendo las instrucciones de [pytorch.org](https://pytorch.org/get-started/locally/). Si no tienes GPU, el notebook funciona automáticamente en `cpu`.)*

---

## 3. Cómo utilizar el notebook

1. Abre la carpeta `DETECCION DE EMOCIONES` en **VS Code** o inicia **Jupyter Lab / Jupyter Notebook** desde esa carpeta:
   ```bash
   jupyter lab
   ```
2. Abre el archivo `Proyecto_Emociones_FER2013.ipynb`.
3. Selecciona el kernel de Python donde instalaste las dependencias.
4. Ejecuta el notebook **de arriba abajo** usando **Restart & Run All** (Reiniciar y ejecutar todo) para asegurar que todas las variables, rutas y semillas (`SEED = 42`) queden definidas en orden.

---

## 4. Qué hace cada sección del notebook

1. **Dependencias y configuración:** importa las librerías, fija las semillas aleatorias (`SEED = 42`) y localiza automáticamente la carpeta `data_rostros/train`.
2. **Carga y exploración del dataset:** recorre las subcarpetas de emociones, construye el `DataFrame` con rutas y etiquetas, y revisa los conteos por clase.
3. **Lectura, validación y limpieza:** lee las imágenes en escala de grises (`48 × 48`), descarta imágenes ilegibles, con dimensiones distintas o completamente negras, y muestra una inspección visual de ejemplos.
4. **División entrenamiento, validación y prueba:** divide el conjunto de forma estratificada en `train`, `val` y `test` manteniendo la proporción de cada emoción.
5. **Extracción de características:** calcula representaciones clásicas de las imágenes (píxeles normalizados, HOG, histograma LBP y estadísticas globales).
6. **Red neuronal convolucional (CNN):** define y entrena `EmotionCNN` en PyTorch (en GPU si está disponible o en CPU), guarda el mejor estado según validación y grafica las curvas de pérdida y exactitud.
7. **Evaluación final en test:** evalúa el modelo entrenado sobre el conjunto de prueba reportando `accuracy`, `F1-macro`, reporte de clasificación y matriz de confusión.

---

## 5. Problemas comunes

- **`StopIteration` o `No existe el directorio: .../data_rostros/train`:** verifica que la carpeta `data_rostros` esté en la misma ubicación que el notebook y que contenga la subcarpeta `train/` con las carpetas de emociones dentro.
- **`NameError` (por ejemplo, `df` o `DATA_DIR` no definidos):** ocurre si ejecutas una celda intermedia sin haber corrido las celdas anteriores. Usa **Restart & Run All**.
- **Entrenamiento lento en la CNN:** si PyTorch imprime `Dispositivo: cpu`, el entrenamiento de la CNN tomará varios minutos por época. Es normal sin GPU.
