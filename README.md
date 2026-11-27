# Detección Automática de Equipamiento de Gimnasio

**Trabajo Práctico Final de Visión por Computadora de la materia Redes Neuronales.**

## Integrantes
- Juan Ignacio Pintarelli
- Juan Cruz Rey
- Aaron Fraga
- Santiago Minnaar Vizzotto
- Paula Goldenhorn

## Objetivos
El trabajo aborda la construcción de un dataset desde cero, recolectando y etiquetando manualmente imágenes de elementos de gimnasio para reentrenar un modelo YOLO Nano de manera que aprenda a detectar tres clases personalizadas: barra, disco y mancuerna.
Los objetivos fueron el correcto etiquetado de las imágenes, la optimización de los hiperparámetros de entrenamiento, el análisis de métricas y la integración del procesamiento de tres modelos en un único resultado: un video donde se observe la **segmentación** de objetos conocidos por modelos YOLO (dataset COCO), **estimación de pose** de las personas detectadas, **detección** de las clases personalizadas y un reporte en tiempo real de la cantidad de objetos detectados por clase.

## Tareas realizadas
- **Dataset**: construcción de dataset propio recolectando imágenes y etiquetándolas en Roboflow.
- **Fine-Tuning**: entrenamiento de modelo YOLO Nano.
- **Evaluación**: análisis de métricas (mAP por clase, Precision, Recall, matriz de confusión).
- **Inferencia**: integración de tres modelos:
  - YOLO Nano Segmentation
  - YOLO Nano Pose
  - Mejor modelo entrenado sobre dataset creado

**Entorno utilizado:** Google Colab - GPU T4.

<img width="1145" height="951" alt="image" src="https://github.com/user-attachments/assets/9e9688a2-42d8-4137-9cbb-a7b02b224754" />
<img width="1707" height="952" alt="image" src="https://github.com/user-attachments/assets/5f6e48b3-7e61-4678-a674-9fd4f5f2d2fd" />
