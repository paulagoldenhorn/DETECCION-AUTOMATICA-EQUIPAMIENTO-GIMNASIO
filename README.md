# Detección Automática de Equipamiento de Gimnasio

**Trabajo Práctico Final de Visión por Computadora, desarrollado en la materia Redes Neuronales.**

El trabajo aborda la construcción de un dataset desde cero, recolectando y etiquetando manualmente imágenes de elementos de gimnasio para reentrenar un modelo YOLO Nano de manera que aprenda a detectar tres clases personalizadas: barra, disco y mancuerna.

## Integrantes
- Juan Ignacio Pintarelli
- Juan Cruz Rey
- Aaron Fraga
- Santiago Minnaar Vizzotto
- Paula Goldenhorn

## Estructura del repositorio
```
├── DETECCION ELEMENTOS GIMNASIO - YOLO Finetuning.ipynb       # Notebook principal (pipeline entrenamiento)
├── DETECCION ELEMENTOS GIMNASIO - YOLO Inferencia.ipynb       # Notebook de inferencia
├── DETECCION ELEMENTOS GIMNASIO - Presentacion.pdf            # Presentación del trabajo
├── DETECCION ELEMENTOS GIMNASIO - Informe.pdf                 # Informe del trabajo
├── Inferencia - Videos/                                       # Directorio de videos resultantes de la inferencia     
```

## Objetivos
- Correcto etiquetado de las imágenes.
- Optimización de los hiperparámetros de entrenamiento.
- Análisis de métricas.
- Integración del procesamiento de tres modelos en un único video donde se observe: 
  - Segmentación de objetos conocidos por modelos YOLO (dataset COCO).
  - Estimación de pose de las personas detectadas.
  - Detección de las clases personalizadas.
  - Reporte en tiempo real de la cantidad de objetos detectados por clase.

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
