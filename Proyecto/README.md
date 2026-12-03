# U-Net para vasos retinianos (FIVES) — ejecución local en Windows

Este código corre en tu computadora, sin internet, una vez instaladas las dependencias.
Lo probé en la nube (Linux, 4 CPU) sobre tu zip corto. No he ejecutado nada en tu PC.

## 1. Instalación (una sola vez)

Requisitos: Python 3.11 a 3.13 (lo probé con 3.13), y unos 4 GB de espacio libre.

Abre PowerShell en la carpeta del código y ejecuta:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install torch==2.15.0 torchvision==0.29.2 opencv-python-headless==5.1.0.95 numpy==2.5.3 matplotlib==3.11.2
```

Si `opencv-python-headless==5.1.0.95` no aparece para tu versión de Python, usa `python -m pip install opencv-python-headless` (sin versión). Lo que importa es que funcione `import cv2`.

Con esto el entrenamiento corre en CPU. No hace falta GPU.

## 2. Dataset

Tu carpeta debe tener esta estructura, que es la que compartiste:

```
C:\Users\TU_USUARIO\...\FIVES A Fundus Image Dataset for AI-based Vessel Segmentation\
  train\Original\*.png
  train\Ground truth\*.png
  test\Original\*.png
  test\Ground truth\*.png
```

El script empareja imagen y mascara por nombre. Si una imagen no tiene mascara (o al revés), lo avisa y la omite. En tu zip corto eso pasó con `15_A.png`.

## 3. Pesos de ResNet34 (opcional, recomendado)

Sin pesos, el modelo entrena desde cero. Con pesos de ImageNet suele converger mejor.

Para tenerlos sin internet durante el entrenamiento, descarga una vez este archivo en tu PC y guárdalo como `resnet34.pth` en la carpeta del código:

https://download.pytorch.org/models/resnet34-b627a593.pth

Después usa `--weights resnet34.pth`. No uses `--pretrained`, porque ese flag descarga los pesos en ese momento.

## 4. Entrenamiento y evaluación

Con los pesos en la misma carpeta:

```powershell
python retina_unet.py --data_root "C:\Users\TU_USUARIO\...\FIVES A Fundus Image Dataset for AI-based Vessel Segmentation" --out "C:\Users\TU_USUARIO\resultados_unet" --size 512 --n_train 300 --n_val 75 --n_test 125 --epochs 50 --bs 4 --lr 3e-4 --patience 10 --weights resnet34.pth --device cpu
```

Sin pesos, quita `--weights resnet34.pth`.

Parámetros útiles:
- `--n_train`, `--n_val`, `--n_test`: tamaño de cada partición. Con tu zip corto usé 11, 3 y 14.
- `--size`: lado de entrada en píxeles, múltiplo de 32. Con 256 es unas 4 veces más rápido, pero pierde detalle en los vasos finos.
- `--epochs` y `--patience`: el entrenamiento se detiene antes si la validación deja de mejorar.

Es normal que la primera línea de salida muestre avisos sobre imágenes sin pareja. No son errores.

## 5. Salidas

Quedan en la carpeta que pasaste en `--out`:

- `best.pt`: pesos del mejor modelo, según Dice de validación.
- `history.csv` y `curves.png`: pérdida y métricas por época.
- `test_metrics.csv`: métricas por imagen de test, a la resolución original.
- `test_summary.json`: media y desviación de accuracy, precisión, sensibilidad, Dice e IoU.
- `test_example_1..4.png`: original, mascara real y predicción.
- `split.json`: qué imágenes entraron en cada partición.

## 6. Tiempo estimado

En este entorno (4 CPU, 512 px, batch 4), medí unos 8 segundos por época con 11 imágenes de entrenamiento, lo que equivale a unos 0.7 segundos por imagen. Con 300 imágenes de entrenamiento, calculo unos 3 a 4 minutos por época, así que 50 épocas toman unas 3 horas. Tu PC puede ser más lento o más rápido. A 256 px, el tiempo baja a alrededor de una cuarta parte.

## Notas

- El script no hace ninguna conexión a internet si no usas `--pretrained`.
- Las métricas son por imagen, con umbral 0.5, y están calculadas a la resolución original de la mascara.
- Es un proyecto académico. No sirve para diagnóstico clínico.
