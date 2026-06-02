---
🎉🐹 **¡Feliz cumpleaños, Katiru!** 🐹🎉
*Un detalle especial para ti en este proyecto.*
---
---
Programa basado en dodle moldeado por SinonShizu
---

# Hamste CAM Shizu :v

**Hamste CAM Shizu :v** es un prototipo de cámara web local optimizado para CPU que convierte los puntos de referencia (landmarks) de tu rostro y manos en imágenes de reacción de hámster en tiempo real. Utiliza MediaPipe Tasks para el seguimiento en vivo de los puntos de referencia faciales y manuales, un perceptrón multicapa (MLP) personalizado en PyTorch para la clasificación basada en puntos de referencia, y un sistema de respaldo (fallback) basado en reglas para que la aplicación funcione incluso antes de que entrenes nada.

## Por qué usar puntos de referencia y un MLP

La clasificación de imágenes en bruto (raw) es más pesada, más difícil de depurar y menos eficiente en cuanto a datos para este tipo de juguete de expresiones. Este proyecto utiliza puntos de referencia normalizados del rostro y las manos como la representación de características principal porque son:

* Rápidos en CPU.
* Más fáciles de aumentar e inspeccionar.
* Más robustos a los cambios de iluminación y fondo.
* Un ajuste más limpio para un pequeño MLP personalizado.

Para la calidad de las expresiones, la ruta de respaldo en vivo también lee las puntuaciones de las formas combinadas (blendshapes) faciales de MediaPipe cuando están disponibles. El modelo v1 todavía se entrena en el vector de puntos de referencia fijo, pero el código ya está estructurado para que los blendshapes se puedan agregar al conjunto de características aprendidas más adelante.

## Características

* Aplicación web en vivo con vista de cámara web, etiqueta, nivel de confianza, FPS, modo y panel de reacciones del hámster.
* Face Landmarker + Hand Landmarker de MediaPipe utilizando la actual API de Tasks.
* Canal de características compartidas de 1000 dimensiones:
  * Rostro `478 x/y`
  * Mano izquierda `21 x/y`
  * Mano derecha `21 x/y`
  * Dos valores de máscara de presencia de manos
* Respaldo basado en reglas que utiliza puntos de referencia y formas combinadas (blendshapes) faciales.
* Emparejamiento de poses en prototipo a partir de tus muestras guardadas, para que las reacciones mapeadas puedan empezar a funcionar antes de un reentrenamiento completo.
* Herramienta de recopilación de conjuntos de datos con atajos de teclado y captura en ráfaga (burst).
* Script de entrenamiento para un MLP configurable en PyTorch.
* Script de evaluación con métricas por clase y una matriz de confusión en texto.
* Recursos (assets) de hámster provisionales generados automáticamente si faltan.

## Estructura del proyecto

```text
doodle-hamster-cam/
├── main.py
├── collect_data.py
├── map_pose.py
├── train.py
├── evaluate.py
├── model.py
├── requirements.txt
├── README.md
├── assets/
├── data/
├── checkpoints/
├── captures/
├── models/
└── utils/
    ├── mediapipe_utils.py
    ├── feature_utils.py
    ├── augment.py
    ├── smoothing.py
    └── display.py

    ## Guía de archivos

* `main.py`: ejecuta la aplicación de cámara web en vivo, carga el modelo cuando está disponible, recurre a las reglas cuando es necesario, suaviza las predicciones y renderiza la interfaz de pantalla dividida.
* `collect_data.py`: captura vectores de características de puntos de referencia etiquetados desde la cámara web y escribe archivos de conjuntos de datos en `data/`.
* `map_pose.py`: copia una imagen de reacción personalizada en `assets/custom/`, la muestra como referencia en vivo y registra muestras mientras imitas esa pose.
* `train.py`: entrena el MLP de PyTorch con vectores de puntos de referencia guardados y almacena el mejor checkpoint.
* `evaluate.py`: carga el checkpoint guardado y reporta la precisión de validación, las métricas por clase y una matriz de confusión.
* `model.py`: define el MLP configurable y los ayudantes para guardar/cargar checkpoints.
* `utils/mediapipe_utils.py`: envuelve la configuración de MediaPipe Tasks, la descarga del modelo, las llamadas de detección y el dibujo de los puntos de referencia.
* `utils/feature_utils.py`: posee el formato de características canónico de 1000 dimensiones, la normalización, la extracción de blendshapes y la puntuación basada en reglas.
* `utils/augment.py`: aplica aumentos de espejo, escala y fluctuación (jitter) a las características de los puntos de referencia durante el entrenamiento.
* `utils/smoothing.py`: suaviza las predicciones por fotograma para reducir el parpadeo en la aplicación en vivo.
* `utils/display.py`: renderiza el diseño de la cámara web/hámster, crea recursos de reacción de hámster provisionales y guarda capturas de pantalla.

## Instalación

Usa Python 3.10+.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Si no pasas las rutas del modelo tú mismo, la aplicación descargará los paquetes oficiales `.task` de MediaPipe en `models/` la primera vez que la ejecutes.

## Ejecutar la aplicación en vivo

```bash
python main.py
```

Opciones útiles:

```bash
python main.py --mode auto
python main.py --mode rule
python main.py --mode ml --checkpoint checkpoints/best_model.pt
python main.py --camera-index 1 --no-selfie
```

**Atajos de teclado en la aplicación en vivo:**

* `q`: salir
* `m`: alternar entre modo ML / modo reglas
* `s`: guardar una captura de pantalla en `captures/`
* `r`: restablecer el búfer de suavizado

**Notas de comportamiento:**

* Si no existe un checkpoint, la aplicación se mantiene en el modo de reglas.
* Si no hay ningún rostro visible, el hámster neutral es el valor predeterminado seguro.
* Si faltan imágenes de hámster, se generan automáticamente archivos PNG de garabatos provisionales en `assets/`.
* El arte del hámster generado por defecto ahora sigue una silueta de garabato-meme (doodle-meme) flexible para que puedas intercambiar mejores recursos manuales más adelante sin cambiar el código.
* Si quieres tu propio paquete de reacciones, coloca archivos en `assets/custom/` con los nombres `neutral.png`, `happy.png`, `shocked.png`, y así sucesivamente. La aplicación prefiere `assets/custom/<label>.png|jpg|jpeg|webp` sobre los archivos provisionales generados.
* Si añades más reacciones mapeadas más adelante, la aplicación en vivo puede utilizar sus muestras guardadas como emparejamientos de prototipos incluso antes de reentrenar el MLP.

## Recopilar datos

```bash
python collect_data.py
```

Si ya tienes una imagen de reacción real y quieres mapear tu pose directamente a ella:

```bash
python map_pose.py --label shocked --image path\to\your\shocked.png
```

También puedes omitir `--label` y derivarlo del nombre del archivo de la imagen:

```bash
python map_pose.py --image path\to\bat_hamster.png
```

Esto hará lo siguiente:

* Copiar tu imagen a `assets/custom/`.
* Crear la etiqueta en `data/class_map.json` si aún no existe.
* Mostrar la imagen junto a la cámara web mientras la imitas.
* Guardar muestras para esa etiqueta.
* Hacer que la aplicación en vivo pueda emparejar prototipos de esa pose a partir de las muestras guardadas.
* Opcionalmente, entrenar de inmediato si añades `--train-after`.

**Atajos de teclado en el recopilador:**

* `1-9` y `0`: elegir una de las primeras 10 etiquetas
* `[` y `]`: recorrer las etiquetas
* `space`: guardar una muestra
* `b`: captura en ráfaga (burst)
* `q`: salir

Por defecto, el recopilador usa este orden de clases:

```text
neutral,happy,shocked,smug,crying,angry,tongue_out,suspicious,peace_pose,phone_pose
```

Puedes sobrescribirlo para un nuevo conjunto de datos:

```bash
python collect_data.py --classes neutral,happy,shocked,peace_pose
```

**Archivos guardados:**

* `data/samples.npy`
* `data/labels.npy`
* `data/class_map.json`
* `data/metadata.json`

## Entrenar

```bash
python train.py
```

Ejemplo:

```bash
python train.py --epochs 40 --batch-size 64 --hidden-dims 256,128,64
```

**Detalles del proceso de entrenamiento:**

* División de entrenamiento/validación reproducible.
* Efecto espejo horizontal.
* Fluctuación (jitter) gaussiana de coordenadas.
* Pequeñas perturbaciones de escala.
* Mejor checkpoint guardado en `checkpoints/best_model.pt`.

## Evaluar

```bash
python evaluate.py
```

Esto reutiliza exactamente los índices de validación almacenados en el checkpoint e imprime:

* Precisión (accuracy) general de validación.
* Precisión (precision) / exhaustividad (recall) / F1 por clase.
* Matriz de confusión en texto.

## Añadir nuevas clases de hámster

1. Ejecuta `python map_pose.py --label tu_etiqueta --image path\to\image.png` o omite `--label` y deja que el nombre del archivo se convierta en la etiqueta.
2. Captura varias muestras mientras imitas esa pose o expresión.
3. Reinicia la aplicación en vivo, o presiona `r` dentro de ella, para que recargue los recursos mapeados y los prototipos de muestras guardados.
4. Entrena con `python train.py` cuando quieras que el MLP completo se optimice sobre el conjunto de etiquetas ampliado.

*Nota: Si aún no agregas arte, la aplicación generará recursos de hámster provisionales automáticamente.*

## Futuras actualizaciones

* Puntos de referencia + blendshapes como un vector de características aprendido en v1.1.
* Comparar el clasificador de poses de mano personalizado con el Gesture Recognizer de MediaPipe.
* Calibración por usuario.
* Modelos temporales ligeros en lugar de suavizado por fotograma.
* Arte de hámster más rico y reacciones animadas.

## Notas

* MediaPipe Tasks sigue siendo una superficie de API de estilo preliminar (preview), por lo que el código está escrito para fallar rápido en caso de discrepancias incompatibles de checkpoints o especificaciones de características.
* El modelo actual está diseñado para inferencia en CPU y como un prototipo local amigable para un portafolio, no para un conjunto de datos de producción masivo.