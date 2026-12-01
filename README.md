# Tarea computacional: SVD y análisis de noticias

Este proyecto estudia si las noticias de distintas categorías comparten vocabulario o muestran patrones propios. El análisis usa una muestra de AG News y aplica TF-IDF y SVD para representar documentos y términos en menos dimensiones.

## Integrantes

- Agustín Pérez
- Carolina Lobos
- Sofía Solorza

## Datos

- **Fuente:** [AG News en Hugging Face](https://huggingface.co/datasets/fancyzhx/ag_news)
- **Categorías:** World, Sports, Business y Sci/Tech
- **Corpus completo:** 127.600 noticias
- **Muestra analizada:** 500 noticias por categoría, 2.000 en total. La selección usa `random_state=67` para poder reproducirla

La primera descarga del conjunto requiere conexión a internet. Al ser un conjunto público, no es necesario configurar un token de Hugging Face para ejecutar el notebook

## Recorrido del notebook

El notebook sigue los nueve pasos del trabajo. En cada uno se explica el procedimiento y se muestran los resultados necesarios para seguir el análisis

1. **Elección y descripción del corpus.** Presentamos la fuente, las categorías y las cantidades del conjunto completo y de la muestra
2. **Hipótesis inicial.** Planteamos qué esperamos observar sobre el vocabulario compartido y las diferencias entre categorías
3. **Preprocesamiento del texto.** Pasamos los textos a minúsculas, usamos la tokenización de TF-IDF, quitamos palabras comunes y definimos qué términos conservar
4. **Construcción de la matriz textual.** Organizamos los pesos TF-IDF en una matriz de términos por documentos, de tamaño 5.225 × 2.000
5. **Cálculo de la SVD.** Calculamos la descomposición a partir de los valores y vectores propios de A.T @ A
6. **Análisis de valores singulares.** Mostramos su decaimiento, comparamos la energía conservada y elegimos cinco componentes como decisión exploratoria
7. **Representación de documentos y términos.** Proyectamos noticias y palabras en los planos de las componentes 1–2 y 4–5
8. **Exploración semántica.** Revisamos palabras en los extremos de las componentes y buscamos términos cercanos mediante similitud coseno
9. **Discusión, limitaciones y conclusiones.** Volvemos a la hipótesis, comentamos los resultados y señalamos los límites de la muestra y del método

## Preparación y ejecución en VS Code

Se requiere Python 3, VS Code y las extensiones **Python** y **Jupyter**. El análisis utiliza las siguientes librerías:

- `NumPy`: operaciones con matrices y cálculo numérico.
- `pandas`: organización y resumen de los datos.
- `scikit-learn`: vectorización TF-IDF y herramientas de análisis de texto.
- `Matplotlib`: generación de gráficos.
- `datasets`: descarga del corpus AG News desde Hugging Face.
- `ipykernel`: ejecución del notebook como kernel de Jupyter.

Instalar las librerías en el entorno de Python seleccionado para el proyecto:

```bash
python -m pip install numpy pandas scikit-learn matplotlib datasets ipykernel
```

Después:

1. Abrir `tarea.ipynb` en VS Code.
2. Seleccionar como kernel el entorno de Python que contiene las librerías indicadas.
3. Ejecutar las celdas en orden, desde el comienzo. También se puede usar **Run All**.

La primera ejecución requiere conexión a internet para descargar AG News desde Hugging Face. En ejecuciones posteriores, puede cargarse desde la caché local